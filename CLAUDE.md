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
- No cross-gem requires in `mrblib/` — dependencies (`picoruby-ili9342`,
  `picoruby-stackchan-led`) are declared in `mrbgem.rake` only.

## Host test

```bash
bundle exec rake test     # 12 tests, 14 assertions, 0 failures
```

Test files:
- `test/frame_parser_test.rb` — tests `StackchanProtocol::FrameParser` directly
- `test/fake_display.rb`, `test/fake_led.rb`, `test/fake_stdio.rb` — mock objects
  required by `test_helper.rb` (kept for completeness; FrameParser itself does not
  use display/LED/stdio)

The contract test (`test_dispatcher_frame_contract.rb`) is NOT in this gem — it
depends on `application.rb` via `RubyClassExtract` and lives in the monorepo.

## mrbgem dependencies

Declared in `mrbgem.rake`:
- `picoruby-ili9342`
- `picoruby-stackchan-led`

## Commit conventions

- Conventional Commits (feat / fix / docs / chore / test)
- English commit messages only
- Local commits are fine without push confirmation; push/PR requires user approval
