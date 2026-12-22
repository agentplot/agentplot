# service-secret-files Specification

## Purpose

Keeps the passwords and tokens of the services private on the machines that run them: where each one comes from, and who can read the copies a service makes of it.

## Requirements

### Requirement: Services take their secrets from clan vars
The linkding, miniflux, ogham-mcp, openclaw, paperless and subcog services SHALL read each password and token that this repository gives them from its clan var when they start.

#### Scenario: Service starts
- **WHEN** one of these services starts
- **THEN** each password and token in the env or config file prepared for it SHALL equal the value of its clan var

#### Scenario: Secret changes
- **WHEN** a clan var gets a new value and the service and the unit that prepares its secrets start again
- **THEN** the service SHALL use the new value

### Requirement: Copies of a secret are private from creation
A copy of a password or token that one of these services makes at startup SHALL be readable only by root and by the user of the process that needs it, from the moment the copy exists. A service SHALL NOT create a readable copy and restrict it afterwards.

#### Scenario: Env file of a system service
- **WHEN** linkding, miniflux, ogham-mcp, paperless or subcog starts
- **THEN** each env file that holds its passwords and tokens SHALL be created with mode 0600 and owned by root

#### Scenario: Env file of the openclaw gateway
- **WHEN** the openclaw gateway starts
- **THEN** the env file that holds its gateway token and provider API keys SHALL be created with mode 0600, owned by the `openclaw` user, in a directory with mode 0700

#### Scenario: Readable copy from an earlier release
- **WHEN** a service starts on a machine where an earlier release left an env file that other users can read
- **THEN** the service SHALL remove that file before it writes a secret, and the new file SHALL be private

### Requirement: No copy of a secret at a fixed path in /tmp
None of these services SHALL write a password or token to a fixed path in `/tmp`.

#### Scenario: Gateway env file is outside /tmp
- **WHEN** the openclaw gateway starts
- **THEN** its env file SHALL be in the runtime directory of the `openclaw` user

#### Scenario: Old gateway env file is removed
- **WHEN** the openclaw gateway starts on a machine that holds `/tmp/openclaw/provider-env`
- **THEN** that file SHALL be removed

### Requirement: Secrets stay off command lines
None of these services SHALL pass a password or token as an argument of a program it runs at startup or activation, where other users can read it in the process list.

#### Scenario: openclaw node writes its config
- **WHEN** the activation of an openclaw node puts the gateway token into `openclaw.json`
- **THEN** no program it runs SHALL have the token in its arguments
- **AND** the config file SHALL hold the token and have mode 0600
