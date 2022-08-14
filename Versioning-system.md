### Overview
The conceptual data structure of blogs will be:  
one blog -> many chapters  
one chapter -> many pages  

Every blog will be have a major.minor.patch (m.m.p) version number attached, and users must be able to see the history of each blog, and be able to easily view each of the versions. A diff tool to see what's changed between each version will be added in future, but is not required for initial release.

### Potential solutions
The two simplest methods for versioning would be:
 1) Store a replica of the entire blog, including every chapter and page, with an incremented version number
 2) Store only the changes between each version.

### Problems
 1) This method would be have very low complexity, however would result in storing repeated data many times, leading to insane database requirements
 2) This method solves the database size issue, however adds a lot of overhead for each request, as it would require stepping through each change to find the final result. (this could perhaps be mitigated by using event sourceing strategies. However, it seems overkill for the problem being solved)

### Real Solution
The problem is very similar to the ones faced by Git (as described [here](https://www.youtube.com/watch?v=lG90LZotrpo)) so we can use the same method to solve our problems with versioning, that git uses to track it's changes.

storing the data in the blow ERD will allow us for updating a single page, and only needing to store the new version of the page changed, and a new set of links (a tree).

![image](https://user-images.githubusercontent.com/67951653/184541350-b6c48b65-fee3-4cf8-a62f-f02971be3be4.png)

This method solves both the computational and sotrage overhead, and will be able to scale as more blogs are added and eddited.