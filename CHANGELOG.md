### Changelog

#### 0.5.1 (Next)

* [#44](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/44): Pin GitHub Actions to commit SHAs, and have Dependabot update ruby-gem-release and its release workflow in one pull request - [@dblock](https://github.com/dblock).
* [#44](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/44): Update danger-pr-comment to 0.4.0 - [@dblock](https://github.com/dblock).
* [#44](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/44): Upgrade ruby-gem-release to 0.12.0 - [@dblock](https://github.com/dblock).
* Your contribution here.

#### 0.5.0 (2026/11/25)

* [#27](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/27): Migrate Danger to danger-pr-comment workflow - [@dblock](https://github.com/dblock).
* [#28](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/28): Consolidate test workflows into test.yml, add Ruby 4.0, MongoDB 8.0, and PostgreSQL 18, update actions, and add the ostruct development dependency needed on Ruby 4.0 - [@dblock](https://github.com/dblock).
* [#29](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/29): Lint Markdown, YAML, and spelling with rubocop-md, rubocop-prose, rubocop-spellcheck, and rubocop-yaml in a separate Lint workflow, and clean up documentation - [@dblock](https://github.com/dblock).
* [#30](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/30): Run CI pushes only on the default branch, cancel superseded pull request runs, cache gems, and bound job times - [@dblock](https://github.com/dblock).
* [#31](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/31): Use the danger/danger-pr-comment v0.3.0 reusable workflows - [@dblock](https://github.com/dblock).
* [#35](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/35): Release with ruby-gem-release through a manually dispatched GitHub Actions workflow and RubyGems Trusted Publishing - [@dblock](https://github.com/dblock).
* [#36](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/36), [#41](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/41): Fix [#21](https://github.com/slack-ruby/slack-ruby-bot-server-events/issues/21), match `view_submission` and `view_closed` callbacks by `view.callback_id` - [@dblock](https://github.com/dblock).
* [#37](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/37): Fix [#7](https://github.com/slack-ruby/slack-ruby-bot-server-events/issues/7), log the key and definition location of a callback that raises an error - [@dblock](https://github.com/dblock).
* [#38](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/38): Fix [#16](https://github.com/slack-ruby/slack-ruby-bot-server-events/issues/16), handle several events, actions, or commands with one callback, e.g. `config.on :event, 'event_callback', %w[pin_added pin_removed]` - [@dblock](https://github.com/dblock).
* [#39](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/39): Document testing callbacks with RSpec - [@dblock](https://github.com/dblock).
* [#42](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/42): Match `block_suggestion` callbacks by `action_id`, for external select menus - [@dedman](https://github.com/dedman), [@dblock](https://github.com/dblock).

#### 0.4.0 (2025/09/22)

* [#18](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/18): Use pagy_cursor in place of cursor_pagination - [@duffn](https://github.com/duffn).
* [#26](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/26): Upgraded RuboCop to 1.80.2 - [@dblock](https://github.com/dblock).

#### 0.3.2 (2022/06/09)

* [#13](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/13): Replace Travis CI with Github Actions - [@CrazyOptimist](https://github.com/CrazyOptimist).
* [#10](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/10): Fix actions endpoint for block dropdowns - [@maths22](https://github.com/maths22).
* [#14](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/14): Added support for Ruby 3.1 - [@CrazyOptimist](https://github.com/CrazyOptimist).

#### 0.3.1 (2021/02/04)

* [#9](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/9): Provide default value when actions are missing in payload - [@nijave](https://github.com/nijave).

#### 0.3.0 (2020/12/30)

* [#6](https://github.com/slack-ruby/slack-ruby-bot-server-events/pull/6): Add support for block_actions interaction type - [@CrazyOptimist](https://github.com/CrazyOptimist).

#### 0.2.0 (2020/07/19)

* Include action type in actions callbacks - [@dblock](https://github.com/dblock).

#### 0.1.0 (2020/07/19)

* Initial public release - [@dblock](https://github.com/dblock).
