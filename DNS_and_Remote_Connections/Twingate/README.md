# Twingate - The VPN killer

Twingate is a Zero Trust Network Access (ZTNA) platform designed to replace legacy or traditional VPNs. It provides a secure, identity-based access to private resources without the need to expose them to the public internet.

# Navigation

- [Upgrading](#upgrading)

# Upgrading

Below are instructions, how to upgrade connectors, specific to each environment.

## Docker

### Check the Container Version

If you'd like to check the currently running version of a Connector in a Docker container, you can do so using the following command:

```
docker exec twingate-connector ./connectord --version
```

In the above example, replace ```twingate-connector``` with the name of the Connector container.
### Updating a Docker Container

The following command can be used to upgrade Connectors that have been deployed on a host using Docker CLI. The script automates:
1. Pulling the latest Connector image (```twingate/connector:1```)
2. Comparing any running containers to the latest image
3. Stopping any out of date containers, deleting them, and restarting them with the same environment variables and the latest image

```
curl -s https://binaries.twingate.com/connector/docker-upgrade.sh | sudo nohup sudo bash
```
