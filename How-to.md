# How to put in place the script

Considering you're using Git and Github Classroom to make the students create their repository, this short tutorial will help you put in place the use of LAWG for your practical work sessions.

In your Github Classroom repository, you have to : 

- Add all executables of LAWG (to make it available for students working on one of the main operating systems)
- Add a minimal `.settings.yml` configuration file containing :
  ```yml
  groups: ["TPA1", "TPA2", "TPA3"] # the groups you manage, used for the identity file creation at first launch
  questions: ["1", "2", "3.1", "3.2", "4"] # all the questions to be answered in the worksheet
  ```
- Adapt the worksheet if necessary to indicate when to "fix" a question
- Add an introduction to explain the script in the worksheet, how it works and some safety instructions:
  - Do not close the script other than with the `exit` command
  - Do not modify the repository without having the script open (changes made outside the script will be deleted when it is launched)