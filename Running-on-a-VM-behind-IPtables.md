If you're running on a vm that is behind an iptables based firewall, there are some extra steps to get the rucio containers to talk to each other 

## Install Instructions 
1. Install Podman and compose 

`sudo apt-get -y install podman; sudo apt-get podman-compose`

1.1. Set a docker alias (optional) 

`alias docker=podman ; alias docker-compose=podman-compose`

2. Clone the main rucio repo and vscode extensions

[Follow these instructions as normal](https://rucio.cern.ch/documentation/developer/setting_up_vscode_dev_env) until you start composing the environments. ["VSCode Tasks"] 

3. Unmask and enable firewalld

```
systemctl unmask  firewalld.service
systemctl enable firewalld.service
```

4. Add podman to the allowed interfaces 

`firewall-cmd --permanent --zone=trusted --add-interface=podman`

5. Verify the firewall is running as intended 

`systemctl status firewalld`

This should show the service is running, with statuses `Loaded: loaded; enabled; present: enabled` and `Active: active (running)`

6. Compose and enter

```
cd .vscode
podman-container -f docker_compose.yml up -d
podman exec -it rucio-dev /bin/bash
bash tools/run_tests.sh -ik

```

## If the firewall stops (which it can do for WHATEVER REASON?) 

```
systemctl unmask --now  firewalld.service
systemctl enable --now firewalld.service

podman-container -f docker_compose.yml restart
podman exec -it rucio-dev /bin/bash
bash tools/run_tests.sh -ikra
```


## Additional Debugging 


