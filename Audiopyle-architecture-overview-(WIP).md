## Work in progress

Single audiopyle system consists of three custom components:
- coordinator
- xtracter
- persister

and needs following four external components to work:
- one or more Backblaze B2 buckets
- one Redis instance for task queue
- one Redis instance for analysis result cache
- one MySQL instance for persisting analysis results

The diagram below shows basic physical architecture overview:
![physical architecture overview](http://i.imgur.com/L4KF3hQ.png)
Bigger image: [physical architecture overview](http://i.imgur.com/L4KF3hQ.png)

Allocating docker containers across available VPSs is not a problem - all of the apps may be located at separate VPSs or may be combined together.