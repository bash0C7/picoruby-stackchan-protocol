# picoruby-stackchan-protocol

PicoRuby mrbgem providing `StackchanProtocol::FrameParser`, a transport-independent
`<key:value,...>` wire-frame parser.

## Scope

This gem provides **only `StackchanProtocol::FrameParser`** — the low-level parser that segments a raw byte stream into `<key:value,...>` frame hashes.

Higher-level business logic (Face DSL, Dispatcher, servo command routing, BLE peripheral) is intentionally **not** in this gem. That logic lives in the consumer's `application.rb` (e.g. `stackchan-picoruby` monorepo), keeping the protocol boundary clean and the gem dependency-light.

## Public API

### `StackchanProtocol::FrameParser`

```ruby
parser = StackchanProtocol::FrameParser.new

# Feed raw bytes (string chunks) as they arrive from any transport.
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

# Malformed frames (no colon, empty body) are skipped:
parser.feed("<XYZ>")  # => []
```

**Frame format**: `<key:value,key:value,...>` — angle-bracket delimited, comma-separated key:value pairs. No nesting.

## Dependencies

`FrameParser` has **no runtime gem dependencies** — it is pure Ruby with no display, LED, or protocol driver imports.

## Installation

In your `build_config` for R2P2-ESP32:

```ruby
conf.gem github: 'bash0C7/picoruby-stackchan-protocol'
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

## License

MIT — see LICENSE.
