## Work in progress

Single audiopyle system consists of three custom components:
- coordinator (single instance)
- xtracter (multiple intances)
- persister (single instance)

and needs following four external components to work:
- Backblaze B2 bucket (one or more)
- Redis used as task queue (single instance)
- Redis instance for analysis result cache (single instance)
- MySQL for persisting analysis results (single instance)

The diagram below shows basic physical architecture overview:
![physical architecture overview](http://i.imgur.com/L4KF3hQ.png)
Bigger image: [physical architecture overview](http://i.imgur.com/L4KF3hQ.png)

Allocating docker containers across available VPSs is not a problem - all of the apps may be located at separate VPSs or may be combined together.

Flow chart - TO DO
Logical packages / dependencies diagram - TO DO