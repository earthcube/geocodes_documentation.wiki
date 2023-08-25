* Monthly
    * DeCODER team meeting
* Weekly
    * DeCODER tech team hackathon (Monday)
    * DeCODER tech team meeting (Thursday)
    * Repository `geocodes_documentation` auto builds in the action (Sunday)

# Systems Status Checklist

## Daily, or as often as needed
* check that websites are available
* check scheduler

## Weekly 
* check github actions on (facetserarch/geocodes/scheduler/gleaner/nabu) to see if any actions failed and have not been addressed
* check status of 'services' aka graph, s3, running services, disk space.

## Monthly
* truncate blazegraph
* remove unused images from portainer/docker
* probably run some reports to see about the status of the data
* (future) create slides on status of repositories for team meeting




# Details

## Check Documentation
open https://github.com/earthcube/geocodes_documentation/actions
see that actions ran over weekend

## Website Checks


## Scheduler Checks
You are checking for several things, mainly did the scheduler and docker/portainer lose communication.

* did a scheduler job complete, and not get removed. Restart run after this step
* is a service detached? is a service running on docker, but not listed in the scheduler. This causes 409 errors, and runs to fail at said step
* did a job just fail 

### did job complete
* open portainer, go to server running dagster, click services, search for 'sch' see what is running, and it it is flagged as completed.
* open scheduler, see if job exists, if so terminate, and restart at step AFTER completed step

### Is a service detached
* open scheduler, look for running jobs, see that list of services in scheduler have same names as running 'sch' servcices
* if there is a mismatch, delete the service

### Job failed or appears to have failed.

#### red
* what failed, why, is is a huge issue, or just a little report.

#### Job seems to be running a long time
* go to containers, search for 'sch' or SOURCE_NAME
* open console for container (use /bin/sh);  cd logs, ls -al logs, tail -f some log name, ps -ef, etc