# Use Case 1 – Lines per Language Ratio
## Description:
This function must scrape the file extensions of all the files in a project in order to determine what language that file is in. It must compute the lines in each file and adds it to the total per language. It then must display this information, along with the number of lines per user per language on a bar chart.
## Triggers:
Clicking the ‘View Lines per Language Ratio” button
## Actors:
### Viewer / User
* Clicks the button for this bar chart and information
## Preconditions:
For useful data, there must be some files of code in the project.
## Main Success Scenario (Goals)
The number of lines of each language in the project is calculated and displayed properly on our website with a bar chart and some percentage metrics.
## Alternate Success Scenario:
If there are no files in the project, then this function does not display any useful data, and the graph will be blank, the ratios will be NaN or not shown.
## Failed End Condition:
There is an error interpreting which file corresponds to which language, or there is a front-end issue in displaying the data.
## Steps of Execution (Requirements):
###  	Create an array (empty) of objects containing:
*  	the languages that are used in the project
*  	that languages correlating number of lines for the project
*  	the users that have contributed with this language
###  	For each new file that uses that language, count the lines and update that language in the array
###  	This information is then available via the augur website
*  	On a bar chart or similar style graph, the number of lines of the project written in each language is shown.
* 	When the corresponding button is clicked, the ratio of lines per user of a given language is computed and shown.
