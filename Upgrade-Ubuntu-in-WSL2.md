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