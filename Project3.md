# Design Doc for Project 3

Single-Server In-Memory Key-Value Server
(no need to submit design doc)

## Primary Server Design
Primary server has four possible stages:
1. Cold start
2. Bootstrapping Secondary
3. Warm Start
4. In Sync

###Cold Start
Upon a cold start, the primary server check for the existence of backup server; if none exist, the primary server immediately jump to the In Sync state by creating a brand new secondary server directly in the In Sync state. If there exists a backup server already, then enter the warm start stage and let backup enter bootstrapping stage.

###Bootstrapping Secondary
This stage will try to start a backup server, and then transfer all data to the backup; if acknowledged, the server enters in sync; if any failure happens, the primary server stays in this stage, kills the secondary server, and start over.

###Warm Start
The primary server will fetch all data from secondary server; after success (a mutual acknowledgement and integrity check), the server enters in sync after secondary server is in sync stage.

###In Sync
The server response to all read requests naturally; upon receiving a write request:
1. The server will update it locally,
2. Send the update to secondary server, and wait for acknowledgement;
3. Respond success after backup server response;
4. If backup server fails or timed out, then rewind this update, response with failure, try to kill the backup and then enters Bootstrapping Secondary stage.

## Backup Server Design
Backup server has four possible stages:
1. Cold start
2. Bootstrapping Primary
3. Warm Start
4. In Sync

###


## Testing