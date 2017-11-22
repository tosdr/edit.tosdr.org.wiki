# Welcome to the phoenix wiki!

Phoenix is the the new tool to contribute on ToS;DR. Developed by @piks3l, @madoleary and @KeThien during Le Wagon bootcamp in Brussels in 2017, it aims at tackling the issues of the MeteorJS version. 

**Contact**
* Contact ToS;DR: team at tosdr.org (general query about the ToS;DR project)
* Contact Phoenix core dev team: phoenix-core at tosdr.org (specific questions about Phoenix)
* IRC channel: https://webchat.freenode.net/?channels=#tosdr
* Twitter: https://twitter.com/tosdr

## Changes
There a number of difference between this version and the previous version. 

### Framework
Previous tool was coded in MeteorJS. Sadely, we couldn't find volunteers to help in the development of the platform. In July 2017, it was decided to switch to Rails (based on Ruby). 

### Rating
Previous tool allowed only admins to create classes on the tool. As it was long and complicated work and unsustainable on the long term, this version implements a rating algorithm that computes the average of the rating of every point to create a class. 

* Each point is rated by users between 0 and 10. The previous tool allowed a 0 to 100 rating which was far too complicated although it allowed better nuance. On this iteration, the choice has been decided to implement the most simple rating system possible. 
* Each service has a class from (A to F, excluding E, considering the A to F rating system), that is calculated on the average of the rating the service has. 

** We are very aware that this type of rating has strong limitations and may reflect false positive or false negative. Nonetheless, it reflects the current database. On the first version on this program, we preferred to concentrate ourselves on building a working tool. The rating system can be discussed furthermore. Please contact the team if you have any inquiries. **
 
### Questions? Issues?

If you have any question, find any bug, please open an issue on github or send an email at team at tosdr.org. 

