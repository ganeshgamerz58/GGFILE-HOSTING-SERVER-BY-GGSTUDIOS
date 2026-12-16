# Security and safe sharing

GGShare gives other devices access to folders on the host computer. Treat remote sharing as a security-sensitive feature.

## Before starting the server

- Share only folders that are intended to be accessible to viewers.
- Set a strong, unique viewer password.
- Set a separate, strong administrator password.
- Keep the host operating system and Node.js updated.
- Avoid sharing folders containing credentials, private keys, personal records, or unrelated private data.
- Use read-only mode when visitors do not need file-management permissions.

## Before enabling internet access

- Understand that a public link makes the service reachable beyond your local network.
- Use authentication even when the link is difficult to guess.
- Keep tunnel tokens and passwords private; never commit them to this repository.
- Review who has access and revoke links or sessions that are no longer needed.
- Stop the server or disable the tunnel when remote access is no longer required.

## Network transport

The local server uses HTTP. A configured Cloudflare or ngrok tunnel can provide an HTTPS public endpoint. Do not assume that a local HTTP connection is encrypted.

## Responsible use

Only share files you own or have permission to distribute. The project should not be used to bypass access controls or expose another person's data.
