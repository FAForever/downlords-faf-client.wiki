# General architecture

[![Overview of Downlord's FAF Client's architecture](https://raw.githubusercontent.com/FAForever/downlords-faf-client/develop/architecture.png)](https://raw.githubusercontent.com/FAForever/downlords-faf-client/develop/architecture.png)

# Connection overview

[![Overview of FAF connections](http://i.imgur.com/LVeLvf9.png)](http://i.imgur.com/LVeLvf9.png)
This image is a little outdated, there is now a seperate programm called ice adpater that is started from the client and that handles all the p2p connectivity stuff that the client used to do.
# Java packages

Packages are divided  [by feature, not layer](http://www.javapractices.com/topic/TopicAction.do?Id=205)

There's still a bit a package mess, especially the package `com.faforever.client.legacy`, this will be cleaned up as we work.

# Get the basic architecture explained

You are new to FAF? Get a quick explanation how FAF works!
[See the video...](https://www.youtube.com/watch?v=lUUDdL05QAA)

# Application design in a paper

[See the paper](https://github.com/FAForever/downlords-faf-client/files/1997740/FAF.Architecture.pdf) Be aware this might also be a little outdated.