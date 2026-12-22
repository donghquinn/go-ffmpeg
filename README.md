# go-ffmpeg

[![Go Reference](https://pkg.go.dev/badge/github.com/donghquinn/go-ffmpeg.svg)](https://pkg.go.dev/github.com/donghquinn/go-ffmpeg)
[![codecov](https://codecov.io/gh/donghquinn/go-ffmpeg/branch/main/graph/badge.svg)](https://codecov.io/gh/donghquinn/go-ffmpeg)

A small, dependency-free Go wrapper around the `ffmpeg` and `ffprobe` CLI tools.
Failures come back as structured Go errors you can match with `errors.Is`
and `errors.As`, so you don't have to dig through raw stderr.

```sh
go get github.com/donghquinn/go-ffmpeg
```

`ffmpeg` (and optionally `ffprobe`) must be installed on the host.

## Usage

```go
ff, err := ffmpeg.New() // looks up ffmpeg/ffprobe in $PATH
if err != nil {
	return err // errors.Is(err, ffmpeg.ErrBinaryNotFound)
}

err = ff.Command().
	Input("in.mov").
	Options("-c:v", "libx264", "-crf", "23").
	Output("out.mp4").
	Overwrite(). // -y; without it an existing output returns ErrOutputExists
	Run(ctx)
```

Options apply to the input or output that follows them, in the same order as
on the ffmpeg command line:

```go
// ffmpeg -n -ss 30 -i in.mp4 -t 10 -c copy clip.mp4
err := ff.Command().
	Options("-ss", "30"). // input option: seek in in.mp4
	Input("in.mp4").
	Options("-t", "10", "-c", "copy"). // output options for clip.mp4
	Output("clip.mp4").
	Run(ctx)
```

Common flags are also available as package constants, which can be mixed with
plain strings. Anything not covered is just a string:

```go
ff.Command().
	Input("in.mov").
	Options(
		ffmpeg.VideoCodec, "libx264", // "-c:v"
		ffmpeg.CRF, "23",             // "-crf"
		ffmpeg.AudioCodec, ffmpeg.Copy, // "-c:a", "copy"
		"-x264-params", "keyint=60",  // plain string
		ffmpeg.Metadata, "title=My Movie",
	).
	Output("out.mp4")
```

See [flags.go](flags.go) for the full list (`Codec`, `NoAudio`, `VideoFilter`,
`Map`, `Seek`, `Duration`, `VideoBitrate`, `PixelFormat`, `MovFlags`, ...).

Pass each flag and value as a separate argument (`"-c:v", "libx264"`). Nothing
is split or run through a shell, so values with spaces need no quoting.

## Option builder

`OptionSet` builds options per case — per rendition, codec or device — from
reusable presets, with typed values (`CRF(23)`, `Size(1280, 720)`,
`Seek(90*time.Second)`):

```go
base := ffmpeg.NewOptionSet().
	VideoCodec("libx264").Preset("veryfast").PixelFormat("yuv420p").
	AudioCodec("aac").MovFlags("+faststart")

hd := base.Clone().VideoFilter("scale=-2:1080").CRF(20)
sd := base.Clone().VideoFilter("scale=-2:480").CRF(26).
	When(mute, (*ffmpeg.OptionSet).NoAudio)

err := ff.Command().
	With(ffmpeg.NewOptionSet().Seek(90 * time.Second)). // input options
	Input("in.mov").
	With(hd).Output("hd.mp4").
	With(sd).Output("sd.mp4").
	Run(ctx)
```

- Single-valued options (`CRF`, `VideoCodec`, `Set(flag, value)`, ...) **replace**
  an earlier value, so a cloned preset can be overridden; `Map`, `Metadata`
  (per key) and `Add` **append**.
- `Clone`, `Merge(sets...)`, `Remove(flag)`, `Has`, `Get`, `When(cond, fn)`.
- `Set("-x264-params", "keyint=60")` / `Flag("-nostats")` for anything without a method.
- `With` skips nil sets and copies its input, and option sets can be mixed
  with `Options(...)` and validated like any other command.

## Validation

Commands can be checked before running ffmpeg:

```go
cmd := ff.Command().
	Options(ffmpeg.ReadRealtime).Input("in.mp4").
	Options("-c:v libx264", ffmpeg.CRF, "high").
	Output("out.mp4")

err := cmd.Validate()
// ffmpeg: invalid command:
//   "-c:v libx264" (for "out.mp4"): contains a space; pass the option and its value as separate arguments, e.g. Options("-c:v", "libx264");
//   "-crf" (for "out.mp4"): invalid value "high": must be a number

var ve *ffmpeg.ValidationError
if errors.As(err, &ve) {
	for _, issue := range ve.Issues {
		fmt.Println(issue.Arg, issue.Target, issue.Message)
	}
}
```

| | `cmd.Validate()` | `ff.Validate(ctx, cmd)` |
|---|---|---|
| Runs ffmpeg | no | once, then cached (~80 ms) |
| Cost per call | ~0.35 µs | ~0.37 µs |
| Inputs/outputs present, empty or flag-like paths, output == input | ✓ | ✓ |
| `"-flag value"` in one string, value without a flag, empty args | ✓ | ✓ |
| Missing / unexpected values for known flags | ✓ | ✓ |
| Value format (`-ss`, `-t`, `-crf`, `-s`, `-b:v`, `-metadata`, ...) | ✓ | ✓ |
| Input-only flag before an output and vice versa | known flags | all flags |
| Options after the last output (ignored by ffmpeg) | ✓ | ✓ |
| Unknown options, incl. codec private options (`-x264-params`) | – | ✓ |
| `-c` encoder/decoder and `-f` format names exist | – | ✓ |

Both return a `*ValidationError` matching `ffmpeg.ErrInvalidCommand`. `Run`
does not validate automatically, so validation never adds cost to a run you
don't ask for. Flags unknown to the built-in table are accepted by
`cmd.Validate()`, and `ff.Validate` checks them against the installed ffmpeg.

Raw arguments are also supported:

```go
err := ff.Run(ctx, "-i", "in.mp4", "-vn", "out.mp3")
```

Probing:

```go
info, err := ff.Probe(ctx, "in.mp4")
fmt.Println(info.Duration(), info.VideoStreams()[0].Width)
```

## Error handling

Every failed process returns an `*ffmpeg.Error`:

```go
type Error struct {
	Binary   string   // "ffmpeg" or "ffprobe"
	Args     []string // arguments passed
	ExitCode int      // process exit code (-1 if it didn't exit normally)
	Message  string   // most relevant line from stderr, e.g. "Unknown encoder 'libx265'"
	File     string   // file the error refers to, if reported
	Stderr   string   // tail of stderr (last 64 KiB)
	Kind     error    // classified sentinel error, or nil
	Err      error    // underlying cause (*exec.ExitError or ctx.Err())
}
```

```
ffmpeg: in.mp4: Error opening input: No such file or directory (exit status 254)
```

Common failures are classified into sentinel errors:

| Sentinel               | Typical cause                                         |
| ---------------------- | ----------------------------------------------------- |
| `ErrBinaryNotFound`    | ffmpeg / ffprobe not installed or not in `$PATH`      |
| `ErrFileNotFound`      | input file or output directory does not exist         |
| `ErrPermissionDenied`  | file not readable / writable                          |
| `ErrOutputExists`      | output exists and `Overwrite()` was not used          |
| `ErrInvalidData`       | corrupt or non-media input                            |
| `ErrEncoderNotFound`   | unknown encoder or not compiled in (`-c:v libx265`)   |
| `ErrDecoderNotFound`   | no decoder for an input stream                        |
| `ErrFilterNotFound`    | unknown filter in `-vf` / `-af` / `-filter_complex`   |
| `ErrUnknownFormat`     | unknown container format / unguessable extension      |
| `ErrStreamNotFound`    | `-map` selects a stream that doesn't exist            |
| `ErrInvalidArgument`   | unknown option or invalid option value                |

```go
var fe *ffmpeg.Error
switch {
case errors.Is(err, ffmpeg.ErrFileNotFound):
case errors.Is(err, context.DeadlineExceeded): // ctx expired, ffmpeg was stopped
case errors.As(err, &fe):
	log.Printf("exit %d: %s\n%s", fe.ExitCode, fe.Message, fe.Stderr)
}
```

## Behavior notes

- `-hide_banner`, `-nostdin` and `-loglevel error` are added automatically so
  ffmpeg never waits on stdin and stderr only holds error messages. Change the
  log level with `WithLogLevel`, and mirror stderr with `WithStderr(os.Stderr)`.
- When the context is canceled, ffmpeg receives an interrupt so it can finalize
  the output, and is killed if it hasn't exited after `WithWaitDelay` (default 5s).

## Performance

The wrapper adds no measurable time to an ffmpeg run: process startup and
encoding dominate. Stderr capture keeps a bounded 64 KiB tail, and error
classification only runs when ffmpeg fails (~0.7 µs for a typical error).

```
BenchmarkRun/exec        ~16.0 ms/op   (plain os/exec)
BenchmarkRun/wrapper     ~16.1 ms/op   (within noise)
BenchmarkClassify/typical    ~740 ns/op   6 allocs/op
```

Run them with `go test -run '^$' -bench . -benchmem`.
