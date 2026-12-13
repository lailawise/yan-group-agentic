based on work at https://github.com/wildwasser/opencode-agents/tree/main

# Installation in Linux

Prereqs:
- Ubuntu 24.04+

## Check Prereq

```bash
cat /etc/os-release
```

## Make a Project

```my-project``` can be any name you choose. 

```bash
mkdir ~/my-project
```
Download or ```git pull``` from https://github.com/lailawise/yan-group-agentic/tree/main into ~/my-project/


## Install Docker Engine and SBX

Run Docker's convenience script with ```SBX=1``` to install Docker Engine and the docker-sbx package together:
```bash
 curl -fsSL https://get.docker.com | sudo SBX=1 sh
```
Install SBX only

To install sbx without Docker Engine on the host, add Docker's apt repository and install the ```docker-sbx``` package:
```bash
 curl -fsSL https://get.docker.com | sudo REPO_ONLY=1 sh
 sudo apt install docker-sbx
```

Sign in to Docker:
```bash
 sbx login
```

The command opens a browser for Docker OAuth. If you do not have a Docker account, create one. 


## Init

```phd-sbx``` can be replaced with whatever name you want for your sandbox.
This is also for connecting OpenAI/ChatGPT, other models will vary.

### OAuth
```bash
sbx secret set openai --oauth
```

This will take you to the browser where you can enter your credentials

### Create and Upgrade
```bash
cd ~/my-project
sbx create --name phd-sbx sbx/opencode:latest .
```

This allows your agents to access these websites for paper searches. Add other resources like PyPI for library discovery.

```bash
sbx policy allow network --sandbox phd-sbx \
  api.crossref.org:443,api.semanticscholar.org:443,export.arxiv.org:443
```

### Copying in Code
Copy your code into the ~/my-project directory, along with any packages you need. Your agents will only have access to files in this directory. s 
It is recommended you keep it organized:
- code in a /code folder
- packages in a /Packages folder
- etc.


### First Run

```bash
sbx run --name phd-sbx
```
Switch model to an OpenAI model with the ```/model``` command. 
Run ```"reply with OK"```


#### Binding Error
If you have a binding error:
Use command ```/exit```. 

```bash
touch ~/.config/sbx/credentials.yaml
code ~/.config/sbx/credentials.yaml
```

Add:
```text
bindings:
  openai:
    oauth:
      domains:
        - auth.openai.com
        - chatgpt.com
```

Restart your computer, or close everything out and log out then log in.
```bash
cd ~/my-project
sbx run --name phd-sbx
```

Switch model to an OpenAI model with the ```/model``` command. 
Run ```"reply with OK"```

Use command ```/setup_env```.

Use command ```/est_unittests``` if you do not already have unit tests. 

Use command ```/exit```. 

## Running

### Open OpenCode in the existing named sandbox.
```bash
sbx run --name phd-sbx
```

### Resume a specific OpenCode session in that sandbox.

When you hit /exit or /quit on any new session, you will get a Session Continue "opencode -s <session-id>"
```bash
sbx run --name phd-sbx -- -s <session-id>
```

#### Aliasing a Session

You can alias a session with the command ```resume-phd``` with the following. You may change the command as needed or for multiple sessions.

```bash
cd ~
code .bashrc
add alias resume-phd = 'sbx run --name phd-sbx -- -s <session-id>' 
```

#### Finding a session 
```bash
sbx exec -it phd-sbx bash
opencode session list
exit
```

# Adjusting your Agents

## AGENTS.md 

```bash
code ~/my-project/AGENTS.md
```

# Other Installs
## Installing Scientific Agent Skills


<!--- TODO:
Adjust agents.md for project using template
giv examples for C++, Python, and MATLAB
 --->




<!---
todo:
docling
read large files in sections: https://opencode.ai/v2/docs/attachments
file paths are non-recursive, how to go down trees?
--->

