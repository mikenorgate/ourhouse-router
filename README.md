# Ourhouse router

`config.yaml` describes router-edge-1, its WAN and OOB interfaces, six tagged LANs, routing, access rules and service credentials. The hardware facts and retained NAT64 addresses are part of the router configuration.

For MAC admission, a device absent from Authentik gets Untrusted VLAN 22. For an enrolled device, `identity.radius.admission.vlan_groups` maps each exact Authentik group name to a network in `config.yaml`. An active device needs one matching group. Edit the map to enable another VLAN.

Open a PR to change the config. The solo profile requires passing **Configuration checks** on main. The boot certificate in `trust/boot.crt` is the existing enrolled authority. The evidence and TPM certificates have independent private keys held outside this repository.

Each active entry under `credentials` names a build environment variable. Store its value under the same name in the `lanrith-signing` GitHub environment. To rotate a value, update that one secret and dispatch **Build router** on main.

A verified base release and its build workflow are pinned together in `platform.lock` at bootstrap. The template opens separate PRs for base and workflow maintenance. A successful main build publishes `deployment-N`; its release notes describe how to verify and prepare the protected installer and update. Installation and reboot are manual.

[Lanrith config template](https://github.com/Lanrith/config-template) · [Lanrith operations](https://github.com/Lanrith/lanrith/blob/main/docs/operations.md)
