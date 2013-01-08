Source control is provided using [github](https://github.com). If you want to contribute, you'll need a github account. You can sign-up for free.

* Repository Details
* Git Version
* Installation of git
* Configuring git for the first time
* Access

# Repository Details
The repository is publicly visible.

* Name and URL
* Administrator Account
* Branches

## Name and URL
The URL for github is [https://github.com](https://github.com). Our project's repository is [health-and-care-developer-network](https://github.com/health-and-care-developer-network/health-and-care-developer-network).

## Administrator Account.
The administrator account is named the same as the repository: [health-and-care-developer-network](https://github.com/health-and-care-developer-network).
The email address is currently `health-and-care-developer-network@stormmq.com`
The password can currently be obtained from [Raphael Cohn](raphael.cohn@stormmq.com).

## Branches
The branches are:-
* `master` - representing the most recent stable release
* `development` - representing the most recent development release

Users may have local branches.

# Git Version
Git version 1.7.10 or later should be used. Git 2.0 is not supported.

# Installation of Git
If your choice of operating system variant isn't listed below (or is incomplete), you might want to add specific instructions to this wiki.

## Mac OS X
Use the version installed by `Homebrew` rather than `MacPorts`, `fink` or specific binary disk images. There is no requirement to use GitHub's client, although if you're a command line newbie it might be helpful.

If you're not familiar with [Homebrew](http://mxcl.github.com/homebrew/) then you're in for a treat.

### Installing Homebrew
The preferred way is to open the terminal and paste the following:-

    ruby -e "$(curl -fsSkL raw.github.com/mxcl/homebrew/go)"

* [Full installation instructions are here](https://github.com/mxcl/homebrew/wiki/Installation).
* [Documentation is here](https://github.com/mxcl/homebrew/wiki).

### Configuring Homebrew
At the shell, type:-

    brew doctor

And fix any problems identified.

### Installing git
Make sure homebrew is up-to-date:-

    brew update

Then install git:-

    brew install git

## Debian / Ubuntu Linux
Open up a terminal or shell. The commands following in code are designed to be typed at a bash shell followed by return.

Firstly, make sure your package repositories are up-to-date and correctly set-up:-

    sudo apt-get update

Optionally, If you're using a freshly built machine, make sure you are completely up-to-date first:-

    sudo apt-get dist-upgrade

Finally, install git:-

    sudo apt-get install git

You may see some noises during these steps about needing a reboot, etc. These have nothing to do with using git, but, if you're going to do further work, it might not be a bad idea to reboot now to make sure everything's tickety-boo.

## RPM based (RedHat, Fedora, etc)
Use yum. We prefer Debian-based Linux - if someone has detailed RPM instructions, please edit this wiki.

## Windows
You're on your own.

# Configuring Git for the First Time
If you've installed git from scratch you'll need to configure it with at least your name and email address:-

    git config --global user.name USER_NAME

where `USER_NAME` is the same as the user name you use on github.

    git config --global user.email EMAIL

where `EMAIL` is usually the same as the email you use on github. This email address may receive spam.

# Access

## Anonymous Access
The repository may be viewed anonymously [online at github](https://github.com/health-and-care-developer-network/health-and-care-developer-network). However, any real work will require a local copy (known as a 'clone').

## Cloning
By convention, we clone the repository in the following locations (open a terminal or shell and change directory to this location, ie the location is the `PWD`).

* Mac OS X: `~/Documents`
* Debian/Ubuntu and other linux: `~/Documents` (exists usually on Ubuntu Desktop; on a clean server, you will need to create this folder).
* Windows: `My Documents\Documents`

## Setting up a github account
If you don't have a github account, you should sign-up at github. Your username and email address used in git should be the same as those on github.

## Read Access
The repository is publicly visible. To get a local copy, make a read-only clone:-

    git clone http://github.com/health-and-care-developer-network/health-and-care-developer-network.git

Note that this is 'read-only' only in the sense that changes can't be pushed back to github.

## Write Access
_Note: Write access uses SSH. Installing git using a package manager will normally have pulled in ssh client dependencies (typically OpenSSH)._

Contact the administrator(s) (above). Provide your github account name and email address. They should then be able to [add you to the repository as a 'collaborator'](https://github.com/health-and-care-developer-network/health-and-care-developer-network/settings/collaboration).

You will then need to make a clone. _This uses a different syntax to that for read access_:-

    git clone git@github.com:health-and-care-developer-network/health-and-care-developer-network.git

Then make sure you do development on the `development` branch:-

    git checkout development

Now create local branch for your edits:-

    git branch local
    git checkout local

### SSH
In order to push to git, make sure you have added your _public_ SSH key to your account. At the time of writing, we recommend using a 4096-bit SSH2 RSA key. Git _ignores_ your SSH user name, and identifies users based on the HASH of your key during SSH handshaking. If you have multiple github accounts, this will cause problems. You'll need to use a ssh config file and edit `~/Documents/health-and-care-developer-network/.git/config`:-

#### Creating a SSH config file (Linux / Mac OS X)
With a text editor, create `~/.ssh/config`. Enter the following:-

    Host github-nhs.com
    	HostName github.com
    	User git
    	IdentitiesOnly yes
    	IdentityFile ABSOLUTE_PATH_TO_PRIVATE_KEY

Replace `ABSOLUTE_PATH_TO_PRIVATE_KEY` with the absolute path to the private SSH key that is paired with the public SSH key used on github.

#### Editing `~/Documents/health-and-care-developer-network/.git/config`
With a text editor, open the above file.
Replace the line

    url = git@github.com:health-and-care-developer-network/health-and-care-developer-network.git

with

    url = git@github-nhs.com:health-and-care-developer-network/health-and-care-developer-network.git

(the difference is `-nhs` on the host name).

### Checking in
Developers with write access should pull the entire repository and switch to the `development` branch, before creating their own local branch. Ready, working, compiling changes from their local branch should be merged with the `development` branch before being pushed to github.

### Gotchas

#### End-of-Line for text files
Git can change CRLF to LF and vice-versa on check in. In general, this is not a good thing for this repository, as some resource are Windows (or POSIX) specific, and use an end-of-line that should not vary (eg when zipping on Linux, we want windows BATch files to use CRLF line endings). If in doubt, check or change the `.gitattributes` file in the root of the repository.

#### Ignored Files
These are controlled by `.gitignore`.
