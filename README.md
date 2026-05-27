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

# Malformed frames (no colon, empty body) are silently skipped.
# The parse error count is available for diagnostics:
parser.parse_error_count   # => Integer
```

**Frame format**: `<key:value,key:value,...>` — angle-bracket delimited, comma-separated key:value pairs. No nesting.

## Dependencies

- `picoruby-ili9342` — provides `ILI9342::Color` constants (used by consumer code)
- `picoruby-stackchan-led` — LED driver (used by consumer code)

Both are declared as mrbgem dependencies so they are available to consumer application code on device.

## Installation

In your `build_config` for R2P2-ESP32:

```ruby
conf.gem github: 'bash0C7/picoruby-stackchan-protocol'
conf.gem github: 'bash0C7/picoruby-ili9342'        # dependency
conf.gem github: 'bash0C7/picoruby-stackchan-led'  # dependency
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

## Host tests

```bash
bundle install
bundle exec rake test
```

Expected: 12 tests, 14 assertions, 0 failures.

## License

MIT — see LICENSE.
