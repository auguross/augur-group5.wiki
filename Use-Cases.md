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


***


# Use Case 2 - Newcomer Orientation
## Description:
The newcomer orientation is a survey or written guide set up by the community manager or another project contributor. It consists of questions about the newcomers technical knowledge level in relevant programming languages, techniques, and processes. Questions will ask the newcomer to assess their own skills such as "Are you comfortable constructing a login page with HTML/PHP" or what programming language they are most proficient in. After completing the orientation survey the newcomer is evaluated based on what skills they possess, the level of skill, what is currently most important to the project, and how many people are already working on each portion.

For example a project has work in Javascript and Python, the Javascript portion was marked more urgent by the community manager, and similar numbers of contributors on each. If a newcomer is more skilled in Javascript they will obviously be directed towards the Javascript portion.If a newcomer has similar proficiency levels they will be directed towards the Javascript portion as it is was indicated to be more urgent.If the newcomer is much more skilled in Python they will be directed towards the Python portion because even though the Javascript is more important it is a better use of this individuals time to use their strengths.

Once a newcomer has been assigned to a portion of the project they could also be sent to a page with important information such as project documentation and contact information for other contributors.

## Triggers:
Newcomers to a project are directed to the orientation by the community manager or it is linked to in the readme.

## Actors:
The community manager or another knowledgeable contributor is a user in charge of setting up the orientation. The newcomer is a user who wants to contribute to the project but needs guidance.

Preconditions 
The community manager must configure the orientation to direct users to the most important part that they are qualified to assist on.

Main Success Scenario (Goals)
The main success scenario is when a newcomer understands what part of the project their talents are best utilized on and given the resources to effectively contribute.

## Alternate Success Scenarios 
Even if the user does not already have any of the skills that are used in the project the orientation questions will introduce the skills so they have a better idea of what they need to learn to be able to help.

## Failed End Condition 
A failed end condition is when the newcomer is not properly guided towards a useful role or given information on how to contribute.

## Extensions

## Steps of Execution (Requirements)
The community manager decides what the different parts of the project are and ranks them on importance.

The community manager writes yes or no questions about the skills needed for different portions and assigns a point value to signify the importance of the skill described in the question.

The newcomer discovers the project and completes the survey.

The system calculates the point totals and evaluates the scores combined with other factors such as the importance of each portion and number of contributors on each.

The system then directs the newcomer to a page that will help them begin contributing.



***


# Use Case 3 - Metric for Users watching a GitHub project.

## Description 
Adding a metric that displays the history of users watching the project will allow the community manager to assess the amount of interest there is in a project outside of the contributors. Active contributors could be driving up other indicators such as number of forks, clones, etc. so this number will more accurately depict the interest of those outside the development of a project. Data could include more specific measurements such as a timeline of watchers by date to illustrate interest over time, all time peak watchers with the date(s) this number occurred, and a timeline of new watchers during a specific time period.

The number of watchers could affect the development of a project. For example, if a project spikes from 100 watchers to 8,000 within a few months the community manager may feel the need to enlist more contributors to meet the higher demand.

## Triggers 
The community manager is using Augur to examine a project.

## Actors 
The community manager.

## Preconditions 
The community manager has selected a project to examine.
Users watching data is available from GitHub API.

## Main Success Scenario (Goals)
The community manager has information on how much attention the project has which could affect what aspects of the project are prioritized and how many resources are dedicated to the project.

## Alternate Success Scenarios 
The contributors have improved morale due to watching numbers indicating that there is interest in the work they are doing.

## Failed End Condition 
The community manager does not learn anything from this information, or the information is inaccurate due to people who are interested, have forked, or have cloned the project but are not “watching”.

## Extensions

## Steps of Execution (Requirements)
Retrieves data on the number of users watching the project
Displays data with information such as total all time watchers, highest peak watchers, and a line graph of number of watchers over a period of time.
