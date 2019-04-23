## Data sources from Github API
### Repositories
https://developer.github.com/v3/repos/

https://developer.github.com/v3/repos/#list-contributors - list contributors

https://developer.github.com/v3/repos/#list-languages - list languages

## Functions:
### Language object constructor:
There will be one object per language. The language object will store the number of lines that each all contributors of that language have written, as well as all the users that have contributed with that language. It does not store which users wrote which lines. We will also have an array of these language objects.

### updateLanguage(extension)
Find matching fileExtension in languagesUsed and add additional lines and contributors that have changed

### printRatios(languagesUsed)
at the moment, it will only print to the terminal, but the goal is for this function to eventually be able to call the necessary functions to update the graphs that will appear on the front-end website on our server.

## Pseudocode
https://pastebin.com/KDneiQaf

## How the different software components communicate
under construction please wear a hard hat

## Sprint 2 Diagram
![Diagram](https://drive.google.com/file/d/1nNk2qV0f5EpgzHcfpj377WHSXP_Qh6wQ/view?usp=sharing)