First, make sure your installation is up-to-date:

```
sudo apt update && sudo apt full-upgrade
```

Close down Ubuntu on WSL, and from PowerShell:

```
wsl -l -v 
# Confirm the distribution name and adjust below if needed
wsl --terminate Ubuntu
```

Restart Ubuntu and:

```
sudo do-release-upgrade
```

If the upgrade fails or hangs you may try running this command first and then retry:

```
sudo apt remove snapd
sudo do-release-upgrade
```

#### References:

https://askubuntu.com/questions/1428423/upgrade-ubuntu-in-wsl2-from-20-04-to-22-04

https://askubuntu.com/questions/1434161/do-release-upgrade-runs-a-bit-and-then-hangs-on-wsl2