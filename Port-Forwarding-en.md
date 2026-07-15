# Port forwarding

Companion supports three modes:

- provider rules, including AirVPN and providers with dynamic ports;
- native Gluetun port forwarding through `/v1/portforward`;
- custom rules for special installations.

After a switch or a detected renewal, Companion can apply the rules and synchronize the listening port with qBittorrent or rTorrent. `on_port_change` hooks can trigger an external action.

For ProtonVPN, the NAT-PMP port is dynamically assigned: do not publish it as a fixed Compose port. Enable port forwarding in the ProtonVPN profile and use the native mode or the provider rule.
