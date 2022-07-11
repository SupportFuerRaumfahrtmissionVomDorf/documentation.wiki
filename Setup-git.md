```
cd
# mkdir .ssh if required
cd .ssh
ssh-keygen -t ed25519 -C "some@username.com" -f github_ed25519  (dont set password)

# test the connection
ssh -i ~/.ssh/github_ed25519 -T git@github.com
Hi someusername! You've successfully authenticated, but GitHub does not provide shell access.

git remote set-url origin git@github.com:SupportFuerRaumfahrtmissionVomDorf/mqttClient-for-Legato.git

```

edit the personal ssh configuration to use the generated key for GitHub:
```
mcedit ~/.ssh/config
Host github
  HostName github.com
  User git
  IdentityFile /home/username/.ssh/github_ed25519
  IdentitiesOnly yes
```
