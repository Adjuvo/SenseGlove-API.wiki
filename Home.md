Welcome to the SenseGlove-API! Here, you can find a more global documentation of the API and its architecture. For a full reference of all classes, namespaces and functions or each API, you should refer to the /doc directory in each API's respective folder.

# Overview
The SenseGlove API consists of two main parts: A "connection library", called **SGConnect**, whose main function is to detect SenseGlove devices and exchange raw data, and a "core library", called **SGCore**, which takes this raw data from shared memory and transforms it into useable variables. SGConnect is integrated into an executable, called **SenseCom**. This program provides a user interface to show the connection status of your devices, and in the future, will be used to handle calibration and firmware updates.

(This wiki page is a work in progress. The links that are clickable are in place)
- [SenseCom Instructions](https://github.com/Adjuvo/SenseGlove-API/wiki/SenseCom---Installation-&-Instructions)
- [Working with SGConnect (without SenseCom)](https://github.com/Adjuvo/SenseGlove-API/wiki/SGConnect-Overview)
- Core API Architecture
- HandPose
- Profiles
- Manual Calibration
- [F.A.Q.](https://github.com/Adjuvo/SenseGlove-API/wiki/Frequently-Asked-Questions)


