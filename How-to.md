# How to put in place LAWG (as a teacher)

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

# How to use LAWG (as a student)

To use LAWG in the context of practical work session, you need to have the following steps:
* Have a way to authenticate to Github
* Clone your repository
* Launch LAWG for the first time to create configuration files

## Authenticate to Github

To authenticate to Github and be able to pull from or push to the remote repository.
To do so, there are 2 ways: via a SSH key or a Personal Access Token (PAT).

### Using SSH

Firstly, you have to generate the SSH key on your computer ([more info here 🔗](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key)).
To do so, you can run this command on Linux: 
```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Then you have to copy the content of your newly generated public key:
```bash
cat ~/.ssh/id_ed25519.pub
```

The last step is to add your SSH key to Github, go [there](https://github.com/settings/ssh/new).

For the title, enter something identifying your computer, and for the key, paste the previously copied public key.

### Using PAT ([more info here 🔗](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens#creating-a-personal-access-token-classic))

Using a PAT to authenticate means you have to generate it through Github and then use it as password when cloning your repository.

Go [there](https://github.com/settings/tokens/new) and set the same values as the following image.
> You can set the expiration to `No expiration date` so you can use it for other labs.

<img width="1000" src="https://github.com/git4school/LAWG/assets/16985364/764ccb94-3e3e-48c0-8a41-0275f88fffee">

***

**After the creation of the PAT, don't forget to copy it right now because you won't be able to do it afterwards!**

<img width="500" src="https://github.com/git4school/LAWG/assets/16985364/95d1834a-73f5-4237-99dc-1e8a0e9d88c7">

***


## Clone your repository

<img width="1148" alt="image" src="https://github.com/git4school/LAWG/assets/16985364/81223459-7640-4292-9789-08bcac7cbed4">

