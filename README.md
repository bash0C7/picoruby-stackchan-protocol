# picoruby-stackchan-protocol

PicoRuby mrbgem providing the wire-frame parser for the StackChan ⇔ PC USB-serial protocol.

## Scope

This gem provides **only `StackchanProtocol::FrameParser`** — the low-level wire parser that segments a raw byte stream into `<key:value,...>` frame hashes.

Higher-level business logic (Face DSL, Dispatcher, servo command routing, BLE peripheral) is intentionally **not** in this gem. That logic lives in the consumer's `application.rb` (e.g. `stackchan-picoruby` monorepo), keeping the protocol boundary clean and the gem dependency-light.

## Public API

### `StackchanProtocol::FrameParser`

```ruby
parser = StackchanProtocol::FrameParser.new

# Feed raw bytes (string chunks) as they arrive from UART/USB-serial.
# Returns an Array of decoded frames (each a Hash of String => String).
# Returns [] when no complete frame is available yet.
frames = parser.feed("<F:1>")
# => [{"F" => "1"}]

frames = parser.feed("<YL:50,T:500>")
# => [{"YL" => "50", "T" => "500"}]

# Handles partial frames across multiple feed calls:
parser.feed("<F:")       # => []
parser.feed("2>")       # => [{"F" => "2"}]

# Multiple frames in one chunk:
parser.feed("<F:1><F:2>")  # => [{"F" => "1"}, {"F" => "2"}]

# Malformed frames (no colon, empty body) are skipped and counted in parse_error_count:
parser.parse_error_count   # => Integer
```

**Frame format**: `<key:value,key:value,...>` — angle-bracket delimited, comma-separated key:value pairs. No nesting.

## Dependencies

`FrameParser` has **no runtime gem dependencies** — it is pure Ruby with no display, LED, or protocol driver imports.

The consuming StackChan application that uses parsed frames to drive Face/Dispatcher logic separately depends on `picoruby-ili9342` and `picoruby-stackchan-led` for rendering and LED output. Those are **not** dependencies of this gem; add them directly in the consuming application's build config.

## Installation

In your `build_config` for R2P2-ESP32:

```ruby
conf.gem github: 'bash0C7/picoruby-stackchan-protocol'
# picoruby-ili9342 and picoruby-stackchan-led are NOT pulled in by this gem.
# Add them separately in your application build config if your Face/Dispatcher
# logic needs them.
```

## On-device usage

```ruby
require 'stackchan-protocol'

parser = StackchanProtocol::FrameParser.new

loop do
  chunk = $stdin.readpartial(64)
  break unless chunk
  frames = parser.feed(chunk)
  frames.each do |frame|
    # dispatch frame to your application logic
  end
end
```

Note: on-device `require` uses the gem name with `picoruby-` prefix stripped and hyphens preserved: `require 'stackchan-protocol'` (NOT `stackchan_protocol`).

In the StackChan application, the input chunk comes from the BLE NUS RX buffer rather than `$stdin` — `FrameParser` is source-agnostic and accepts any string chunk.

## Host tests

```bash
bundle install
bundle exec rake test
```

Expected: 12 tests, 14 assertions, 0 failures.

## License

MIT — see LICENSE.
