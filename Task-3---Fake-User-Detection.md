Steps:

1. insert reviewer's username
2. the algorithm calculate the similarity between the reviewer and all of the other reviewers in the database [link](https://neo4j.com/docs/graph-algorithms/current/labs-algorithms/jaccard/)
   * consider the reviews on one specific hotel or not?
   * select the users in which the similiraty is too high.
3. check the similiarity on which hotels have been reviewed. ( If the user and the others have reviewed the same hotels with the same votes maybe could be a botnet attack.
   * select the users in which the similiraty is too high.
4. ......