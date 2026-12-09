# Changelog

## [v0.2.20](https://github.com/runapi-ai/claude/releases/tag/v0.2.20) - 2026-12-09

### Fixed
- Update Claude skill model descriptions and clarify that claude-sonnet-5-5 and claude-haiku-5-5 use Anthropic Messages only.


## [v0.2.19](https://github.com/runapi-ai/claude/releases/tag/v0.2.19) - 2026-11-30

### Added
- Document claude-fable-5-2 request limits.

### Changed
- Remove the claude-fable-5-2 pending integration notes; the model now supports the same protocols as claude-fable-5-1.


## [v0.2.18](https://github.com/runapi-ai/claude/releases/tag/v0.2.18) - 2026-10-15

### Added
- The supported model table now lists claude-sonnet-5-5, served through Anthropic Messages, as the Sonnet 5 successor for everyday coding and agents.
- The supported model table now lists claude-haiku-5-5, served through Anthropic Messages, as the lowest-cost Claude model with higher rates above 100K-token prompts.


## [v0.2.17](https://github.com/runapi-ai/claude/releases/tag/v0.2.17) - 2026-09-30

### Changed
- The supported model table now describes claude-opus-5-5 as the Claude model for long-running agentic coding and knowledge work.


## [v0.2.16](https://github.com/runapi-ai/claude/releases/tag/v0.2.16) - 2026-09-29

### Added
- claude-opus-5-5 is listed among the supported Claude models and accepts Anthropic Messages, OpenAI Chat Completions, OpenAI Responses, and Gemini contents like the other current Claude models.


## [v0.2.15](https://github.com/runapi-ai/claude/releases/tag/v0.2.15) - 2026-09-04

### Added
- Add claude-fable-5-1 to the supported model list.


## [v0.2.14](https://github.com/runapi-ai/claude/releases/tag/v0.2.14) - 2026-08-12

### Changed
- Document Claude authentication, request, result verification, and stop boundaries in the primary recipe, with compatibility protocols loaded only when required.


## [v0.2.13](https://github.com/runapi-ai/claude/releases/tag/v0.2.13) - 2026-08-10

### Changed
- Complete marketplace distribution for the RunAPI Claude skill.


## [v0.2.12](https://github.com/runapi-ai/claude/releases/tag/v0.2.12) - 2026-07-28

### Added
- List claude-opus-5 in the model table so the skill surfaces the latest Opus tier.


## [v0.2.11](https://github.com/runapi-ai/claude/releases/tag/v0.2.11) - 2026-07-18

### Changed
- Remove the retired Claude 4 launch model IDs from the supported-model tables.
- Keep the currently serviceable Claude model roster unchanged.

## [v0.2.10](https://github.com/runapi-ai/claude/releases/tag/v0.2.10) - 2026-07-08

### Changed
- Publish the Claude skill v0.2.10 release with refreshed RunAPI routing metadata.

## [v0.2.9](https://github.com/runapi-ai/claude/releases/tag/v0.2.9) - 2026-07-02

### Changed
- Supported models table is now generated from the RunAPI catalog (the `/v1/models` source of truth).
- Added `claude-fable-5` and the dated Claude 4 / 4.1 snapshots that are currently callable.

## [v0.2.8](https://github.com/runapi-ai/claude/releases/tag/v0.2.8) - 2026-06-24

### Changed
- Clarify Claude protocol compatibility across Anthropic, OpenAI-compatible, and Gemini contents clients.

## [v0.2.7](https://github.com/runapi-ai/claude/releases/tag/v0.2.7) - 2026-06-18

### Added
- claude-fable-5 in supported models

## [v0.2.6](https://github.com/runapi-ai/claude/releases/tag/v0.2.6) - 2026-06-01

### Changed
- Align skill with upstream Input Contract and public API vocabulary changes
- Update endpoint definitions and field constraints
