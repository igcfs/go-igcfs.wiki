# Introduction

## Problem description

FAI International Gliding Commission (IGC) has formulated file format and encodings for the recording of gliding flights. These standardization efforts revolutionized the equipment manufacturing as well as data logging. Various websites have appeared to allow users upload of IGC track files. Subsequently, we can observe a slow migration towards electronic record keeping and flight logbooks. There have been also a number of websites dedicated for formal and informal competitions among paragliders and glider pilots, among others, [xcontest.org](xcontest.org) or [xcportal.pl](http://xcportal.pl). There are many more, usually specific to a particular country. 

The current situation of various small "islands" of data, isolated in individual services is less than ideal. It is difficult to obtain good coverage of flight zones as some pilots use only systems specific to their country, and those IGC files are never visible to other pilots that might have also used the same flying sites, but use a different system to store and view their IGC logs. 

This project aims at solving this. Having a single storage for all IGC files would benefit everyone, as it would allow free and frictionless research on flying areas and analysis of thermals, conditions, and flight trajectories. Having a single system, however, is hard to achieve, and, it would represent a single point of failure. The solution inherently must be distributed.

[IPFS](http://ipfs.org) is an example of single and global distributed filesystem that allows storage of various files. It would allow storage of IGC files too, among other things. However, such a generic and robust solution, often used for large multimedia files, such as video, is not ideal in the context of dealing with IGC files.  Nevertheless, IPFS is an ideal starting point, that offers necessary capabilities for IGC distributed filesystem.

The IGC files are relatively small, immutable, and self-describing. They contain metadata records that specify their origin, owner, equipment used, and so on. They are also verifiable based on the FAI IGC specification and can be validated. 

The IGC filesystem takes an advantage of the nature and properties of IGC files and offers a global, robust and efficient solution for storing, searching and retrieving IGC files. 

## Distributed file systems

![Storage evolution](https://raw.githubusercontent.com/wiki/igcfs/go-igcfs/figures/ds_taxonomy.png)