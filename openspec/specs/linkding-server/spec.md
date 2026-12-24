## Purpose

The server role of the linkding service: a linkding instance in an OCI container behind Caddy, with its data in the consumer's PostgreSQL and optional sign-in through Kanidm.

## Requirements

### Requirement: Linkding runs as a container behind Caddy
The server role SHALL run linkding as a podman container on port 9090 and serve it through Caddy with HTTPS at `settings.domain`. It SHALL open port 443 in the firewall and SHALL NOT open port 9090.

#### Scenario: Server deployed
- **WHEN** a machine has the linkding server role with `domain = "links.example.com"`
- **THEN** Caddy SHALL serve `links.example.com` over HTTPS and pass its requests to linkding on port 9090

### Requirement: TLS comes from the kit's Caddy module
The server role SHALL take its TLS configuration from the `caddy-cloudflare` module of agentplot-kit.

#### Scenario: Certificate configuration
- **WHEN** the server role is evaluated
- **THEN** the virtual host of `settings.domain` SHALL hold the value of `config.caddy-cloudflare.tls`

### Requirement: The consumer provides the database
The server role SHALL run no database server. Linkding SHALL connect to PostgreSQL at `10.0.0.1:5432`, to the database `linkding` as the user `linkding`, with the password of the shared clan var `linkding-db-password`, which the role generates.

#### Scenario: Password shared with the database host
- **WHEN** the database host and the linkding server both declare the generator `linkding-db-password`
- **THEN** linkding SHALL connect with the same password that the database host reads

### Requirement: Optional sign-in through Kanidm
When `settings.oidc.enable = true`, the server role SHALL enable linkding's OIDC sign-in with PKCE against the Kanidm server at `settings.oidc.issuerDomain`, with the machine's name as the client id. OIDC SHALL be off by default.

#### Scenario: OIDC enabled
- **WHEN** a machine sets `oidc.enable = true` and `oidc.issuerDomain = "auth.example.com"`
- **THEN** the container SHALL get the Kanidm endpoints of `auth.example.com` and the client secret of the clan var `oidc-linkding`

#### Scenario: OIDC left off
- **WHEN** a machine does not set `oidc.enable`
- **THEN** the container SHALL get no OIDC setting

### Requirement: Data persists under /persist
The server role SHALL keep linkding's data in `/persist/linkding` and Caddy's in `/persist/caddy`.

#### Scenario: Container replaced
- **WHEN** the linkding container is replaced by a new one
- **THEN** the new container SHALL use the data in `/persist/linkding`
