## Work in progress

### Audiopyle system - basics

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
![basic physical architecture overview](http://i.imgur.com/L4KF3hQ.png)
For bigger image click here: [basic physical architecture overview](http://i.imgur.com/L4KF3hQ.png)

Allocating docker containers across available VPSs is not a problem - all of the apps may be located at separate VPSs or may be combined together.

### Centralized logs, performance monitoring - concepts for future

In case development goes little further, there will be urgent need to have logs centralized and gather some performance monitoring for each container. The diagram below casts more light on how it should conceptually work. The choose of implementations may change over time.

![physical architecture overview](http://i.imgur.com/3SEU8bU.png)
For bigger image click here: [physical architecture overview](http://i.imgur.com/3SEU8bU.png)

The gray arrows shows communication without need of further development from our side - the APIs are built-in within docker.

### Phase IIa: Feature post-processing

Next step would be to post-process features we are extracting and add some labels for future Machine Learning. So now we would want to have nice overview of feature values - which will be handled be Visualizer module, and the metadata for analyzed tracks (album, year, tags etc.) - will be downloaded by Scraper. Below you can find diagram illustrating flow:
![phaseIIa physical architecture overview](http://i.imgur.com/m85mOAl.png)
For bigger image click here: [physical architecture overview](http://i.imgur.com/m85mOAl.png)

Flow chart - TO DO
Logical packages / dependencies diagram - TO DO