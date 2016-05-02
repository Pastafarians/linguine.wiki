Deployment on a server is very similar to deployment on a local machine, but with a few tweaks for enhanced logging and performance. 

## Environment Variables
Configure environment vars via `export"<VAR_NAME>"=<VALUE>`:

`NODE_ENV`: Configures which database instance to use. Make sure it remains on `development`

`LINGUINE_THREADS`: Configure how many threads are used in the analysis thread pool by the Python server. Make sure this value is under 10 to avoid memory leaks

`LINGUINE_MAX_FILESIZE_KB`: Determines how large of a corpus can be uploaded. Defaults to `35`(kb: Approx 500 words) 

## Systemd Configuration

Systemd is an awesome tool to manage the uptime of server instances and processes. It is not required to run a production instance of linguine, but is used to drive `nlp.rit.edu`

All systemd jobs that the app uses are located in the base root of the linguine repository under [scripts](https://github.com/Pastafarians/linguine/tree/master/scripts). 

.service files can be used by systemd as documented [here](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/sect-Managing_Services_with_systemd-Unit_Files.html) 

### Starting linguine w/ systemd

First, make sure MongoDB is running as documented. Then:
`sudo service linguine-node restart`
`sudo service linguine-python restart`

### Checking systemd logs

`journalctl` can be used to check the logs of running processes on a linux or unix system. queries beginning at the most recent logs for the linguine node or python services are as follows: 

`sudo journalctl -u linguine-node -f ` or
`sudo journalctl -u linguine-python -f `

There are many params you can pass to journalctl for more fancy log queries. [Here is a brief tutorial](https://www.freedesktop.org/software/systemd/man/journalctl.html) if you're interested.

## Setup and Deployment
Just clone and configure an instance of linguine as described in the [local development guide found here.](https://github.com/Pastafarians/linguine/wiki/Local-Project-Setup)

## nlp.rit.edu cridentials
Ping Justin Peterson @jmp3833 at jmp3833@rit.edu if you need access to deployment creds :) 