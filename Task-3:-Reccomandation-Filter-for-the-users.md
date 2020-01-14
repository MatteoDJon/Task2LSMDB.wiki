Steps:

1. insert reviewer's username
2. the algorithm select all of the hotels that has been reviewed "well" from the user
3. find all the other user that have been made a good review on this hotels and find all the other hotels that have been "well reviewed" by them.
4. filter the hotel that are selected in the step 1.
5. calculate the similarity from the hotels selected [link](https://neo4j.com/docs/graph-algorithms/current/labs-algorithms/similarity/)
   * similarity in terms of reviews vote performed on its
6. select the the more similar hotel and display it.
