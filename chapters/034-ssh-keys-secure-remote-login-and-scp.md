# Chapter 034: SSH Keys, Secure Remote Login, and scp

## Goals

Understand SSH client/server basics, connect to an authorized host, create and protect a key pair, verify host identity, and copy files securely.

## 1. What SSH does

SSH provides encrypted remote login and other secure network functions. The client connects to an SSH server, usually on TCP port 22, though deployments can use another port. A server must be reachable and configured to accept your account and authentication method.

Only connect to systems you own or are authorized to administer.

## 2. Connect to a host

~~~bash
ssh username@server.example
~~~

Replace the example account and hostname with values provided by the system owner. On first connection, SSH may ask whether to trust the server's host key. Verify the fingerprint through a trusted channel before accepting it, especially for important systems. A warning that a host key changed can indicate legitimate reinstallation, but may also indicate interception; do not ignore it without verification.

Exit the remote shell with exit.

## 3. SSH keys

An SSH key pair consists of a private key and a public key. The private key stays with you and must be protected. The public key can be installed on an authorized server.

Generate an Ed25519 key pair, when supported:

~~~bash
ssh-keygen -t ed25519 -C 'your-label'
~~~

Choose a secure passphrase and store the private key safely. The default private key path is commonly under ~/.ssh. Do not send the private key to anyone or upload it to a public repository. Back it up only through an approved encrypted process.

Share the public key file ending in .pub only with the intended service owner. Never confuse it with the private key.

## 4. Agent and passphrases

An SSH agent can hold decrypted key material for a session so you do not repeatedly enter the passphrase. Agent behavior and setup depend on the environment. Do not add private keys to an agent on a shared or untrusted machine.

A passphrase protects a private key if the file is copied; it does not help if the unlocked key or agent is compromised.

## 5. Copy files with scp

Copy a local file to a remote home directory:

~~~bash
scp report.txt username@server.example:~
~~~

Copy from a remote host to the current directory:

~~~bash
scp username@server.example:~/report.txt .
~~~

Recursive directory copying uses -r, but first verify source and destination. scp option behavior can vary across OpenSSH versions and may use SFTP internally. For robust synchronization, administrators may use rsync over SSH.

## 6. SSH configuration

The client configuration is commonly stored in ~/.ssh/config. It can define host aliases, usernames, keys, and ports. Configuration files should be readable only by the owner where required by OpenSSH. Consult ssh_config before editing.

Do not store passwords or private key content in the config file. Confirm which identity and host a shortcut resolves to before connecting.

## 7. Troubleshooting

- **Connection timed out:** check host, route, firewall, VPN, and server availability.
- **Connection refused:** the host may be reachable but no SSH service is listening at that address/port.
- **Permission denied (publickey):** confirm username, installed public key, key offered by client, and server policy.
- **Host key changed:** verify through an independent trusted channel; do not blindly delete known_hosts entries.
- **Private key permissions are too open:** restrict access using the method documented for your operating system and OpenSSH version.
- **scp path error:** check quoting, remote path, and whether the account can access it.

## 8. Exercises

1. Which part of an SSH key pair must remain private?
2. What does the .pub suffix normally indicate?
3. Why verify a server host-key fingerprint?
4. What should you do if a trusted host's key changes unexpectedly?
5. What does scp provide?
6. Is it safe to publish a private key in a repository if the repository is private?
7. What information should you check after “Permission denied (publickey)”?

### Answers

1. The private key.
2. It is the public key, intended to be shared with the authorized server or service.
3. To ensure you are connecting to the intended server rather than an impersonator.
4. Pause and verify the change through an independent trusted channel.
5. Encrypted file copying over SSH, subject to the client/server configuration.
6. No. Repositories can be exposed, copied, or accessed by unintended people; private keys should never be committed.
7. Username, server account's authorized public key, client identity selection, file permissions, and server policy.

## 9. Hands-on challenge

On a machine and account you control, inspect the SSH client version and existing public keys. Do not display or share private key files. If authorized and you do not already have a suitable key, create a protected test key.

### Example solution

~~~bash
ssh -V
ls -l "$HOME/.ssh"
~~~

List only public-key names, for example files ending in .pub. If creating a new key, use ssh-keygen -t ed25519 -C 'practice-key' and choose a strong passphrase. Do not install it on a server without authorization.

## Key takeaways

- SSH encrypts remote sessions and file transfer.
- Verify host identity, especially at first connection or after a key-change warning.
- Keep private keys private and protect them with a passphrase.
- scp copies data between authorized systems.
- Never ignore unexpected host-key changes.

## Further reading

- [OpenSSH manual pages](https://www.openssh.com/manual.html)
- [OpenSSH: ssh-keygen](https://man.openbsd.org/ssh-keygen)
- [OpenSSH: ssh_config](https://man.openbsd.org/ssh_config)
- [OpenSSH: scp](https://man.openbsd.org/scp)
