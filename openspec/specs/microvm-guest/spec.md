## Purpose

The guest role of the microvm service: what a Clan machine gets when it runs as a MicroVM on a host of the same inventory.

## Requirements

### Requirement: A guest runs under cloud-hypervisor on its host
The guest role SHALL run the machine as a MicroVM, under cloud-hypervisor by default, on the machine that its `host` setting names. The guest SHALL have one TAP interface, named `eth0` inside the guest, with a MAC address derived from its hostname. The consumer SHALL provide the bridge and the guest's address.

#### Scenario: Network interface of a guest
- **WHEN** a machine has the guest role
- **THEN** it SHALL have one TAP interface that the guest sees as `eth0`
- **AND** its MAC address SHALL stay the same from one build to the next

### Requirement: A guest's state is kept on its host
The guest SHALL mount, through VirtioFS, the host's `/nix/store`, and from the host's `/data/microvm/<guest>` its sops keys, its SSH host keys, its journal and `/persist`.

#### Scenario: Guest restarted
- **WHEN** a guest stops and starts again
- **THEN** it SHALL have the same SSH host keys, sops keys and `/persist` as before
