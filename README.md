# newrdp1

newrdp1 is a single GitHub Actions workflow that provisions a free Windows remote desktop. Triggered manually, the workflow (named "REDP") runs on a `windows-latest` runner, enables Remote Desktop, creates an RDP user, and exposes the machine over Tailscale so it can be reached as a remote desktop. Note that the workflow disables Network Level Authentication and opens TCP port 3389, which weakens the machine's security — only run it on a disposable runner and lock it down before any real use.

## Links

- [Tailscale](https://tailscale.com)
