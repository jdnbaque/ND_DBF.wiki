# Contents
[Whatt's this all about?](#Def "The one-liner definition of git and Github.")  
[Setting things up](#HowTo1 "Hot to get it")  
[Getting Started](#HowTo2 "Hot to use it")  
[Beyond Getting Started(uploading and downloading updates)](#Beyond "What's next?")


## <a name="Def"></a>The one-liner definition of git and Github.
Git is (sort of) a protocol that allows a repository (folder) to be distributed amongst many users. It is a great tool for collaboration, tracking changes of code, and keeping a history of these changes. Github is the website that makes the code-colab process user-friendly(ish) with an emphasis on open-source/licence concepts, allowing anyone to clone (download a copy of) a public repository and make changes (to their local coy) as they please; those changes can be suggested to the repo owner for improvements. One of the greatest things about git is the *commit* feature. Every time someone makes a commit, the state of the repository is saved, this allows you to roll back to an older version of the repo/code if things get a little messy. If you're not afraid to use the command line, you're going to have a good time.

## <a name="HowTo1"></a>How to get it
Let's not forget that Google is our friend on this one but more importantly, [GitHub Docs](https://docs.github.com/en/github/getting-started-with-github/set-up-git) has some pretty neat content.  
That being said, there are hundreds of ways to do this but this is what I found was the easiest way, and if you want to trust my tutorial, here it goes:

### Setting up
1. [Download](https://git-scm.com/downloads) and install git. You'll most likely end up with a **Git Bash** added to your programs and the needed protocols installed. The Git Bash program is essentially a Unix shell emulator (the command line of Linux systems) that allows you to interact with git using Linux commands.

2. While things are installing you can sip on your favorite soda as you create a GitHub account. Be mindful of the email you use, you may need it later.
 
3. Set up your Git Username by opening Git Bash and typing the following command:  
``` $ git config --global user.name "PurpleKangaroo" ```  
Note: you don't have to be a *PurpleKangaroo*

4. Set up the email address you want to use for commits (updating the repo). You can use the email address you used to create your GitHub account or the private address GitHub gives you when you create your account (Found in your GH settings, emails tab). In Git Bash:  
``` $ git config --global user.email "email@example.com"```  
and this should print out the email address you just typed in (can never be too sure):   
```$ git config --global user.email```

5. You are ready to roll. Create a GitHub Repository for your project(s) directly from the website. 

## <a name="HowTo2"></a>How to use it
If you haven't created a repository of your own, no worries. You can start by *cloning* an existing repo. When you clone a repository, all the files and folders within that repo will be downloaded to a folder on your computer. I created a folder named "GitHub Stuff".

1. Go into your folder, right-click, and Open Git Bash here. Alternatively, you can simply open Git Bash and navigate to your folder of choice using the command line.

2. Using the https address of the repository you want to clone, type the clone command in Git Bash:
``` git clone https://github.com/sample/sample.git" ```   
A *.git* (hidden) file will be created in that folder and will keep the address of the repo at the ready in case you want to download updates or upload changes to it at any point. This means it's ok to move the folder anywhere or delete it if you no longer need it.  
You now have the code you wanted.

3. This may ask you to log into GitHub or confirm your credentials, just follow the steps.

## <a name="Beyond"></a> Getting around and doing things
To make changes to a repository you either need to be the owner, request privileges to the owner, or create a pull request; just shoot that person an e-mail, text, tweet, or slack message with your GitHub username and they will add you to the list of contributors.

### As an authorized collaborator
In the git folder:
#### Updating local repo
``` git  status ``` Will tell you if your local copy of the repository is up to date  
``` git pull ``` downloads the latest version of a repository (only the updates). This is recommended to do before making commits.  
#### Uploading Changes
``` git add .``` Adds all edited files to the list of changes to commit.  
``` git commit -m "Short description of updates"``` Saves the state of the repository with all the changes you've made.  
``` git push``` Uploads your changes to the remote repository

