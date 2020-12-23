(WIP)

This page will deal with the inner workings of the SGConnect library, how you can use it and what that means for SenseCom.

# The SGConnect Library
This C++ library is used to start up and dispose of a background process, which will search for and exchange data with connections that match a SenseGlove identifier. 

# SenseCom and SGConnect
SenseCom is essentially a user-interface around the data received from the SGConnect process.

# Multiple programs using SGConnect
Only one program can initialize the SGConnect background process, and that program is responsible for keeping that process alive. When it goes out of scope, so should the other programs.