based on work at https://github.com/wildwasser/opencode-agents/tree/main

# Installation in Linux

Prereqs:
- Ubuntu 24.04+

## Make a Project

```my-project``` can be any name you choose. 

```bash
mkdir ~/my-project
mkdir ~/my-project/.opencode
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
sbx exec -it -u agent phd-sbx opencode upgrade 2.2.7
sbx exec -u agent phd-sbx opencode --version
```
Verify this returns 2.2.7

### First Run

```bash
sbx run --name phd-sbx
```
Switch model to an OpenAI model with the ```/model``` command. 
Run ```"reply with OK"```

Use command ```/exit```. 


#### Binding Error
If you have a binding error, do: 
```bash
touch ~/.config/sbx/credentials.yaml
code ~/.config/sbx/credentials.yaml
```
Add:
bindings:
  openai:
    oauth:
      domains:
        - auth.openai.com
        - chatgpt.com


Restart your computer, or close everything out and log out then log in.
```bash
cd ~/my-project
sbx run --name phd-sbx
```

Switch model to an OpenAI model with the ```/model``` command. 
Run ```"reply with OK"```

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

sbx exec -it phd-sbx bash
opencode session list
exit

# Adjusting your Agents

## AGENTS.md 

code ~/my-project/AGENTS.md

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

