# picoruby-stackchan-protocol

Standalone mrbgem providing `StackchanProtocol::FrameParser` — the wire-frame
parser for the StackChan ⇔ PC USB-serial protocol.

## Scope boundary (important)

This gem contains **only FrameParser**. Face DSL, Dispatcher, servo command
routing, BLE peripheral, and application business logic are intentionally **not**
here — they live in the consumer's `application.rb`. Do not add application-level
code to this gem.

## On-device require

```ruby
require 'stackchan-protocol'
```

The gem name on-device strips `picoruby-` and keeps hyphens. Underscored form
(`stackchan_protocol`) only works on host via `$LOAD_PATH`; on-device it raises
`LoadError`.

## PicoRuby compatibility

- No `require` of sibling files inside `mrblib/` — PicoRuby compiles all
  `mrblib/**/*.rb` into the gem automatically; explicit intra-gem requires cause
  `LoadError` on device.
- No `defined?`, `Hash#fetch`, `String#reverse`, `String#rjust`, inline `rescue`,
  `proc`, `lambda`.
- No cross-gem requires in `mrblib/` — this gem has no runtime dependencies.

## Host test

```bash
bundle exec rake test
```

Test files:
- `test/frame_parser_test.rb` — tests `StackchanProtocol::FrameParser` directly

The contract test (`test_dispatcher_frame_contract.rb`) is NOT in this gem — it
depends on `application.rb` via `RubyClassExtract` and lives in the monorepo.

## mrbgem dependencies

`FrameParser` has no runtime gem dependencies. Only `picoruby-picotest` is
declared as a test dependency in `mrbgem.rake`.

## Commit conventions

- Conventional Commits (feat / fix / docs / chore / test)
- English commit messages only
- Local commits are fine without push confirmation; push/PR requires user approval
- No comments in code. Code carries How, tests carry What (the test name), commit
  messages carry Why. Keep only what the toolchain reads (magic comments, type
  annotations, rigor/steep directives).
