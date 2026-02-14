## How to Install
    curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh
    sudo bash ./wazuh-install.sh -a -i
**NOTE THE PASSWORD GENERATED! At the end of the install, it will generate a password you will need to login in. Take a screenshot or write this down.**
## How to Access the Dashboard
Navigate to the IP address `https://SERVER-IP` and login into the account, using the username `admin` and the password generated.
## Agent Configuration
### Create Group
1.  In Wazuh dashboard: **Management**, then **Groups**
2.  Click "Add new group"
3.  Name it
4.  Save
### Deploy Agent
**Generate deployment commands:**

1.  Go to **Agents**, Then **Deploy New Agent**
2.  Configure:
    -   **OS**: Red Hat/CentOS
    -   **Version**: CentOS 6 or higher
    -   **Architecture**: x86_64
    -   **Server address**: 172.16.200.10
    -   **Agent group**: Linux
3.  Copy the generated commands
### Agent Installation:
All you have to do is run the command line that is presented by the Dashboard! You can do this! Then run:

		sudo systemctl enable wazuh-agent
		sudo systemctl start wazuh-agent

## Directory Structure
```
/var/ossec/
├── bin/              # executables and scripts
├── etc/              # config files
│   └── ossec.conf    # agent config
├── logs/             # agent logs
│   └── ossec.log     # main log file
├── queue/            # message queues
├── var/              # runtime files and process IDs
│   └── run/          # PID files
├── wodles/           # wazuh modules
└── ruleset/          # copy of detection rules

```

## Main files
### Main configuration: `/var/ossec/etc/ossec.conf`
### Agent logs: `/var/ossec/logs/ossec.log`