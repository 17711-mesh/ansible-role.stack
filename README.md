# Ansible Role: mesh_17711.stack

This role provides a generic and robust solution for orchestrating containerized application stacks using Podman and systemd Quadlet units. It automates the deployment, management, and lifecycle control of multi-container applications, integrating them seamlessly with the systemd user session.

## Table of Contents

*   [Synopsis](#synopsis)
*   [Features](#features)
*   [Requirements](#requirements)
*   [Role Variables](#role-variables)
*   [Example Playbook](#example-playbook)
*   [Testing](#testing)
*   [Changelog](#changelog)
*   [License](#license)
*   [Author Information](#author-information)

## Synopsis

The `mesh_17711.stack` role simplifies the management of containerized applications defined by Compose files. It converts these definitions into native systemd Quadlet units, allowing for rootless execution and full integration with systemd's powerful service management capabilities. This role handles the entire lifecycle, from initial deployment to stopping, starting, restarting, and enabling/disabling services, while also tracking run-time metadata.

## Features

*   **Generic Stack Orchestration**: Deploy and manage any multi-container application defined by a Compose file.
*   **Podman & Quadlet Integration**: Leverages Podman for container runtime and systemd-quadlet for generating native systemd unit files (container, network, volume).
*   **Systemd User Services**: Manages container stacks as rootless systemd user services, ensuring isolation and adherence to best practices.
*   **Full Lifecycle Management**: Supports `deploy`, `undeploy`, `start`, `stop`, `restart`, `enable`, and `disable` actions for comprehensive control.
*   **User Management**: Optionally manages the dedicated user account under which the container stack operates, including `loginctl linger` for persistent services.
*   **Run-state Tracking**: Automatically generates detailed JSON run records for each stack invocation, capturing essential metadata for auditing, monitoring, and debugging.
*   **Idempotent**: Designed for idempotence, ensuring consistent results and minimizing unintended changes upon repeated execution.

## Requirements

*   Ansible (version 2.15 or higher)
*   Podman
*   `systemd-quadlet`
*   The `mesh_17711.compose_to_quadlet` Ansible role (as a dependency)

## Role Variables

A comprehensive list of variables and their default values can be found in `defaults/main.yml`. Key variables include:

*   `mesh_17711_stack__user`: The user under which the stack will run.
*   `mesh_17711_stack__manage_user`: Whether the role should manage the stack user.
*   `mesh_17711_stack__quadlet_dir`: Directory for generated Quadlet unit files.
*   `mesh_17711_stack__compose_file_path`: Path to the input Compose file.
*   `mesh_17711_stack__unit_name`: Base name for the generated systemd units.
*   `mesh_17711_stack__action`: The desired action (`deploy`, `undeploy`, `start`, `stop`, `restart`, `enable`, `disable`).
*   `mesh_17711_stack__enable_linger`: Whether to enable `loginctl linger` for the stack user.

## Example Playbook

Here's an example of how to use the `mesh_17711.stack` role to deploy a DNS stack:

```yaml
- name: Manage DNS stack via generic mesh_17711.stack role
  hosts: all
  become: true

  vars:
    mesh_17711_stack__name: "dns"
    mesh_17711_stack__ops_user: "ops"
    mesh_17711_stack__quadlet_dir: "/home/ops/.config/containers/systemd"
    mesh_17711_stack__compose_file_path: "/tmp/dns-stack.compose.yml"
    mesh_17711_stack__quadlet_target_unit: "dns-stack"

    # Example: deploy + enable + start + create run file
    mesh_17711_stack__action: "deploy"

  tasks:
    - name: Apply generic stack orchestration
      ansible.builtin.import_role:
        name: mesh_17711.stack # Assuming the role is installed via galaxy or available in roles_path
      tags:
        - mesh_17711_stack
        - stack
```

## Testing

This role includes Molecule tests with the Podman driver to ensure its functionality and idempotence. Refer to the `molecule/` directory for detailed testing configurations.

To run the Molecule tests, navigate to the role's root directory and execute:

```bash
molecule test
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a detailed history of changes.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Author Information

This project is maintained by [The 17711 Frame](https://17711.org).