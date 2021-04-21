## This page describes the runbook for deploying SLADB to a new server or re-deploying it to an existing server.

### Prerequisites
#### Git
- Log into the server and make sure that Git Bash is installed
>- If Git Bash is not installed, then download and install it [here](https://git-scm.com/downloads).
>- Once Git Bash is installed, then type and run the following commands
```
> cd d:
> mkdir Projects
> cd Projects
> git clone git@github.com:NYCParks-data/SLADB.git --recursive
```

Translation:
- Change directories (and Drive) to the D: (the data storage drive)
- Make a new directory named "Projects"
- Change directories to the Project folder
- Clone the SLADB repository to the projects location, using recursive to also download the contents of the sub-modules (or embedded repository)

#### Linked Servers

#### Credential Files

#### Running the Batch File

