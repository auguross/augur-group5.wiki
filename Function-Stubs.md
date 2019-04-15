We apologize that these are not in the appropriate place or more complete.


# Use Case 1

```
findRatio(repository) {
   var project[ ] = GitHubAPI(repository);

   for(i = 0; i < project.count-1; i++){
      project[i].ratio = (project[i].lines/math.count(project[i].users));
      
      output(project[i].ratio);
   }
}
```


# Use Case 2

```
//questionnaire is a 2 dimensional array with 1) the answer from 1-5 and 2) the weighted score of the question
calculateScores(questionnaire){
   var score = 0;

   //sums the numerical scores for each question multiplies by their given ‘weight’ or importance
   for(i = 0; i < questionnaire.count-1; i++){
      score += (questionnaire[i][0] * questionnaire[i][1]);
      }	
      Return score;
}
```


# Use Case 3
```
function(repository) {
   var watchers = GitHubApi(repository);
   output(watchers);
}
```
