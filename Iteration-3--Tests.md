# Iteration 3

In this iteration, we will have a functional algorithm at our position.We will **test our Algorithm against existing Algorithms that find vertex separator in graph** like [metis](http://glaros.dtc.umn.edu/gkhome/metis/parmetis/overview), [KaHIP](https://github.com/schulzchristian/KaHIP/).<br/>
In addition, we will be working with  system that computes all minimal models of a propositional theory -[WASP](http://alviano.github.io/wasp/) and **test our own theory against it**, we will check on same examples and see if there is improvement in run time.

 
## Total Estimation
We estimate the work length to be at 4 weeks
The software would:
* Create Test class that will read from TEXT file with graph format  and then we could test several graph formats. [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/68)
* Make memory tests on find node separator in Graph Algorithm. [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/76)
* Compere my algorithm against KaHIP algorithm. [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/78)
* Make memory usage tests of wasp program. [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/75)
* Compere my algorithm against Metis. [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/77)
* Test find minimal model - 160 Rules. [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/37)
* Test find minimal model - 400 Rules . [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/47)
* Test Graph construction with large set of rules . [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/46)
* Test find minimal model - 1200 Rules and up . [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/48)
* Create **NEW** method to find node separator as a result of the TESTS . [here is issue link](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/66)


 At the end of this iteration, we would have also defined software requirements and also our software design, according Mentors requests.

## Retrospective - goals and results:
### Process, Methods & Tools
* After testing with Grid graph [issue](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/67), Omri had to change algorithm to find node separator [issue](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/65).Now tests will postpone after construction the new algorithm, and after they will be made on the new algorithm.
* We used Eclipse as our main developing environment. Each of us written his code on his own local machine while we performed the actual merging, building and compiling on a single machine (Eclipse  is a resource hog program).

## Rules:
* Adi  will work on Rules data structure creation.
* Omri will work on graph data structure creation.

# Missions finished until now:

* Graph return set of sources to rules data structure and it [find minimal model for set of rules by using davis putnam](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/issues/24) 
* **we are able to find minimal module to small set of clauses** .
* create method that dismantle Strongest Connected component
*  Receive a set of vertexes from graph DS and put values on each vertex- also checks if the values we put in the variables return SAT if so we change rules DS by the values we found and if not we try different values for the variables
 
## Issue Management:
[link to issues](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/milestone/5)
# Documentation
## Manuals:
* [User Manual](#)
* [Developers-Manual](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/wiki/Developer-Manual#Developer-Manual)

# Iteration Conclusion:
**Omri have to change Theory to the "Theory that use K-edge connected component" to "Finding small balanced separators" [link](http://www.wisdom.weizmann.ac.il/~feige/Microsoft0407/fpt.pdf). After test with grid like graph failed to find node separator but return a result with that separate one node each time.
Now I implement the new theory and preform test on it.**<br/>
Our team works very well together, we have via meetings on skype an also have a Whatsapp group and Gitter group , where all the members always stay connected and updated. We also work closely with our mentors and as a result we found a bug after test were done on "K-edge connected component",we Created new method to find node separator.

# Next iteration [Iteration 4](https://github.com/mazmaz2k/Modular-Construction-of-Minimal-Models/wiki/Iteration-4-Final-Review#iteration-4--final-review)
