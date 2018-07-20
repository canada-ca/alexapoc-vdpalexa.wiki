Create a new project
```batch
REM Prerequisites: your ask account has been configured (ask init)
REM Windows Key + R
cmd
REM Enter Key
mkdir alexa-projects
cd alexa-projects
ask init
ask new
REM Notes for helloworld: a-z A-Z - _ (no space)
dir
cd helloworld
code .
REM Once you're done exploring and modifying the code,
REM run the next command to deploy your code in Alexa Skills
ask deploy
```
