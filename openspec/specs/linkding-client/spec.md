## Purpose

The client role of the linkding service: named clients made by `mkClientTooling`, each with its own command, skill and API token for one linkding instance.

## Requirements

### Requirement: Linkding client role declares a skill, a CLI and a token
The linkding client role SHALL be made by `mkClientTooling` from one skill, the `linkding-cli` package and one secret. It SHALL declare no MCP server, so its clients have no MCP flags. The CLI package and the skill SHALL be in the service's own directory.

#### Scenario: Targets of a client
- **WHEN** a machine has a linkding client
- **THEN** the client SHALL have the flags `cli`, `claude-code.skill`, `agent-skills`, `openclaw.skill` and `agent-deck.skill`
- **AND** it SHALL have no `claude-code.mcp` or `agent-deck.mcp` flag

### Requirement: Each client has its own instance settings
Each client SHALL set `base_url`, the address of its linkding instance, which has no default. It SHALL accept `default_tags`, a list of strings that is empty by default.

#### Scenario: Client without an address
- **WHEN** a client sets no `base_url`
- **THEN** evaluation SHALL fail, since the option has no value

### Requirement: Each client's command reaches its own instance
The CLI wrapper of a client SHALL have the client's `name` and SHALL run `linkding-cli` with `LINKDING_BASE_URL` set to the client's `base_url` and `LINKDING_API_TOKEN` read from the client's secret file. `linkding-cli` SHALL offer the operations of the bundled OpenAPI spec through restish, and SHALL stop with an error when either variable is not set.

#### Scenario: Two clients on one machine
- **WHEN** a machine has the clients `personal` with `name = "linkding"` and `work` with `name = "linkding-work"`, each with its own `base_url`
- **THEN** `linkding` and `linkding-work` SHALL be two commands, each of which calls its own instance with its own token

#### Scenario: Variable missing
- **WHEN** `linkding-cli` runs without `LINKDING_API_TOKEN`
- **THEN** it SHALL exit with an error that names the variable

### Requirement: Each client's token is prompted
Each client SHALL have its own clan vars generator, `agentplot-linkding-<client>-api-token`, which asks for the token with a hidden prompt.

#### Scenario: Two tokens
- **WHEN** `clan vars generate` runs for a machine with the clients `personal` and `work`
- **THEN** the operator SHALL be asked for two tokens, one for each client
