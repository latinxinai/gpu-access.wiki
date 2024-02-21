## SSH keys

SSH keys are authentication credentials. Functionally SSH keys resemble passwords. They grant access and control who can access what. In [identity and access management](https://www.ssh.com/iam/), they need similar policies, provisioning, and termination as user accounts and passwords. One cannot have confidentiality, integrity, or any guarantees of continued availability of systems without controlling SSH keys.

Technically the keys are cryptographic keys using a [public key cryptosystem](https://www.ssh.com/cryptography). However, functionally they are authentication credentials and need to be managed as such. 
[source](https://www.ssh.com/academy/ssh-keys)

## Create and configure SSH key

To create and configure your SSH keys see this 
- [DIGITAL OCEAN](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server) 
- [Github](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

After you create your ssh keys you will see at `~/.ssh/`,  two files like this 

```bash
id_ed25519 #Key (Never share this file)
id_ed25519.pub  # Public key (share this only with trustable people)
```



