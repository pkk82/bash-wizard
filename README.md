# BashWizard

BashWizard is a collection of bash scripts that aims to turn your shell environment into a powerhouse of productivity by setting up useful aliases and functions. 
With BashWizard, you can simplify complex tasks, save time, and make your command-line experience more enjoyable.


## Getting Started

Follow the steps below to set up `bash-wizard` in your shell environment:

1. Clone the repository to your local machine:
    ```bash 
    git clone https://github.com/pkk82/bash-wizard.git
    ```
2. Navigate to the bash-wizard directory:
    ```bash
    cd bash-wizard
    ```
3. Run the installation script:
    ```bash
    ./install.sh
    ```
    The installation script will automatically add the necessary entries to your **.bashrc** (or **.zshrc** for macOS) file to enable the aliases and functions in every new shell session.
4. Restart your terminal or run the following command to apply the changes to your current session
    ```bash
    source ~/.bashrc
    ```
5. Congratulations! You are now an BashWizard user. Explore the provided aliases and functions by typing `bash-wizard` in your terminal.

## Update README.md

To automatically update the README.md file with the latest aliases and functions, run the following script:

```bash
./updateREADME.md.sh
```

## Aliases & Functions

### BASHWIZARD
    # bash-wizard help
    bw

    # bash-wizard update
    bwu

### CLAUDE
    # run claude with CLAUDE_CONFIG_DIR set to nearest .claude dir containing .claude.json up the hierarchy (fallback: $HOME/.claude)
    claude

### D2
    # d2 -w <file> -o /tmp/<file>.svg
    d2w

### DIRENV
    # direnv allow
    da

### DOCKERCOMPOSE
    # docker compose
    dc

    # docker compose up
    dcu

    # docker compose start
    dcstart

    # docker compose stop
    dcstop

    # docker compose up -d
    dcud

    # docker compose up -d --build
    dcudb

    # docker compose down
    dcd

    # docker compose down -v
    dcdv

    # docker compose restart
    dcr

    # docker compose down && docker compose up -d
    dcdud

    # docker compose down -v && docker compose up -d
    dcdvud

    # docker compose down && docker compose up -d --build
    dcdudb

    # docker compose down -v && docker compose up -d --build
    dcdvudb

    # docker compose exec <service> /bin/bash
    dcbash <service>

    # docker compose exec <service> /bin/sh
    dcsh <service>

    # docker compose logs <service>
    dcl <service>

    # docker compose logs -f <service>
    dclf <service>

### DOCKER
    # docker
    d

    # docker stop all running containers
    dsa

    # docker remove all containers
    dra

    # docker exec -it <container> /bin/bash
    dbash <container>

    # docker exec -it <container> /bin/sh
    dsh <container>

### ENGLISH
    # download two mp3 files with British and American pronunciation for provided word
    english-download-mp3-pronunciation-from-google

    # download two mp3 files with British and American pronunciation for provided sentence
    english-generate-mp3-pronunciation-in-hearling

    # rename mp3 files downloaded from hearling.com to have _uk and _us suffixes
    english-rename-mp3-files-downloaded-from-hearling

    # print JavaScript script to download mp3 files from hearling.com
    english-print-js-script-to-download-mp3-files-from-hearling

### FIND
    # find files in given directory containing a term
    fgr <dir> <term>

    # display content of files with given name in given directory
    fca <dir> <filename>

    # find and remove directories with given name in given directory
    frmd <dir> <dir name>

    # find and remove files with given name in given directory
    frmf <dir> <file name>

### GITBATCH
    # git pull for all repositories in the given directory if on main/master; otherwise git fetch
    gbp [dir]

    # git checkout <main branch> && git pull for all repositories in the given directory
    gbcmp [dir]

### GIT
    # git pull
    gp

    # git pull --all
    gpall

    # git status
    gs

    # git tag --list <tag pattern>
    gtl <tag pattern>

    # git tag --sort=version:refname | tail -n <number>
    gtl-latest <number>

    # git tag --sort=-version:refname | tail -n <number>
    gtl-oldest <number>

    # git tag <tag>
    gt <tag>

    # git tag --delete <tag>
    gtd <tag>

    # git push --delete origin <tag>
    gtdo <tag>

    # git fetch
    gf

    # git push origin <current branch>
    gpo

    # git push origin --all
    gpoall

    # git push origin HEAD~1:refs/heads/<current branch>
    gpo1

    # git push origin HEAD~2:refs/heads/<current branch>
    gpo2

    # git push origin HEAD~3:refs/heads/<current branch>
    gpo3

    # git push origin HEAD~4:refs/heads/<current branch>
    gpo4

    # git push origin HEAD~5:refs/heads/<current branch>
    gpo5

    # git push origin HEAD~6:refs/heads/<current branch>
    gpo6

    # git push origin HEAD~7:refs/heads/<current branch>
    gpo7

    # git push origin HEAD~8:refs/heads/<current branch>
    gpo8

    # git push origin HEAD~9:refs/heads/<current branch>
    gpo9

    # git push origin --tags
    gpot

    # git pull && git push origin <current branch>
    gppo

    # git push gh <current branch>
    gpgh

    # git push gh --all
    gpghall

    # git push gh --tags
    gpght

    # git push bb <current branch>
    gpbb

    # git push bb --all
    gpbball

    # git push bb --tags
    gpbbt

    # git checkout <branch>
    gc <branch>

    # git checkout -b <branch>
    gcb <branch>

    # git branch
    gb

    # git branch -v
    gbv

    # git branch -r
    gbr

    # git branch -r -v
    gbrv

    # git branch -D <branch>
    gbd <branch>

    # git branch --merged
    gbm

    # git branch --set-upstream-to=origin/<branch> <branch>
    gbsuto

    # git log --oneline -n 1
    gl1

    # git log --oneline -n 2
    gl2

    # git log --oneline -n 3
    gl3

    # git log --oneline -n 4
    gl4

    # git log --oneline -n 5
    gl5

    # git log --oneline -n 6
    gl6

    # git log --oneline -n 7
    gl7

    # git log --oneline -n 8
    gl8

    # git log --oneline -n 9
    gl9

    # git log --oneline -n 10
    gl10

    # git log --oneline -n 11
    gl11

    # git log --oneline -n 12
    gl12

    # git log --oneline -n 13
    gl13

    # git log --oneline -n 14
    gl14

    # git log --oneline -n 15
    gl15

    # git log --oneline -n 16
    gl16

    # git log --oneline -n 17
    gl17

    # git log --oneline -n 18
    gl18

    # git log --oneline -n 19
    gl19

    # git log --oneline -n 20
    gl20

    # git log -n 1 with author and email
    gla1

    # git log -n 2 with author and email
    gla2

    # git log -n 3 with author and email
    gla3

    # git log -n 4 with author and email
    gla4

    # git log -n 5 with author and email
    gla5

    # git log -n 6 with author and email
    gla6

    # git log -n 7 with author and email
    gla7

    # git log -n 8 with author and email
    gla8

    # git log -n 9 with author and email
    gla9

    # git rebase -i HEAD~1
    gri1

    # git rebase -i HEAD~2
    gri2

    # git rebase -i HEAD~3
    gri3

    # git rebase -i HEAD~4
    gri4

    # git rebase -i HEAD~5
    gri5

    # git rebase -i HEAD~6
    gri6

    # git rebase -i HEAD~7
    gri7

    # git rebase -i HEAD~8
    gri8

    # git rebase -i HEAD~9
    gri9

    # git rebase --continue
    grc

    # git rebase --abort
    gra

    # git cherry-pick
    gcp

    # git cherry-pick --continue
    gcpc

    # git cherry-pick --abort
    gcpa

    # git remote -v
    grv

    # check if inside git repository, "1" inside, "0" outside
    g-c

    # display current branch
    g-cb

    # display main branch
    g-mb

    # git checkout <main branch>
    gcm

    # git checkout <main branch> && git pull
    gcmp

    # git rebase origin/<main-branch>
    grom

    # git merge origin/<main-branch>
    gmom

    # remove merged branches
    gbdm

    # git reset --soft HEAD~1
    gsr1

    # git reset --soft HEAD~2
    gsr2

    # git reset --soft HEAD~3
    gsr3

    # git reset --soft HEAD~4
    gsr4

    # git reset --soft HEAD~5
    gsr5

    # git reset --soft HEAD~6
    gsr6

    # git reset --soft HEAD~7
    gsr7

    # git reset --soft HEAD~8
    gsr8

    # git reset --soft HEAD~9
    gsr9

    # git reset --hard HEAD~1
    ghr1

    # git reset --hard HEAD~2
    ghr2

    # git reset --hard HEAD~3
    ghr3

    # git reset --hard HEAD~4
    ghr4

    # git reset --hard HEAD~5
    ghr5

    # git reset --hard HEAD~6
    ghr6

    # git reset --hard HEAD~7
    ghr7

    # git reset --hard HEAD~8
    ghr8

    # git reset --hard HEAD~9
    ghr9

    # git stash -u
    gsu

    # git config --global core.pager cat
    gdp (git-disable-pager)

    # git config --global core.pager cat
    git-disable-pager

    # git config --global user.name <username> && git config --global user.email <email>
    git-set-global-committer <username> <email>

    # git config --global pull.rebase true'
    git-set-global-pull-rebase

### GRADLE
    # find closest gradlew between $PWD and / (so the wrapper works from any subdirectory)
    gr-find-wrapper

    # true if the argument is a Gradle option whose value is the next argument (so that value is left untouched)
    gr-opt-takes-value

    # gradle wrapper: uses the closest gradlew up the directory tree (falls back to gradle), and rewrites any argument that is a directory containing a gradle build to -p <dir>, so each alias takes an optional [dir] argument (e.g. grcb [dir] builds dir)
    gr_

    # gradle build
    grb [dir]

    # gradle clean build
    grcb [dir]

    # gradle build -x test
    grbst [dir]

    # gradle clean build -x test
    grcbst [dir]

    # gradle check
    grch [dir]

    # gradle spotlessApply
    grsa [dir]

    # gradle tasks
    grta [dir]

    # gradle tasks --group application (only the Application tasks section)
    grtaa [dir]

    # gradle bootRun, optionally with spring profile
    grbr <profile> [more gradle args...]

### HISTORY
    # find history containing all given terms
    hg <term> [<term> ...]

### HTPASSWD
    # encrypt a string using BCrypt hashing for use in Spring applications
    htpasswd-hash-bcrypt-spring <string>

### INTELLIJ
    # launch IntelliJ IDEA with current directory as project
    ii

    # set maven user settings file in ./.idea/workspace.xml to settings.xml found by mvn-find-settings, so IntelliJ resolves dependencies like the mvn_ aliases
    ii-sync-maven-settings

### JAVA
    # check if java class is main class
    jim <class file path>

    # encrypt a string using BCrypt hashing for use in Spring applications
    j-bcrypt-hash <string>

    # encrypt a string using SHA256 hashing for use in Spring applications (PKCE in OAuth)
    j-sha256-hash-url <string>

### KILL
    # kill process listening on given port
    kill-process-on-port

    # terminate process listening on given port
    terminate-process-on-port

### KIND
    # kind get clusters
    kigc

    # kind get nodes
    kign

    # kind delete cluster --name <cluster>
    kidc <cluster>

    # docker stop $(kind get nodes --name <cluster>)
    kidnc <cluster>

    # docker start $(kind get nodes --name <cluster>)
    kiupc <cluster>

### KUBERNETES
    # kubectl
    k

    # kubectl cluster-info
    kci

    # kubectl get nodes
    kgn

### LATEX
    # latexmk -pvc
    lmk

### MACOS
    # replaces the right command key with right option key
    macos-replace-right-command-and-right-option

    # shows hidden files in finder
    macos-show-hidden-files-in-finder

### MAVEN
    # find closest .m2/settings.xml between $PWD and $HOME (excludes $HOME itself as it's the default)
    mvn-find-settings

    # true if the argument is a Maven option whose value is the next argument (so that value is left untouched)
    mvn-opt-takes-value

    # maven wrapper: auto-detects local .m2/settings.xml up the directory tree, and rewrites any argument that is a directory containing a pom.xml to -f <dir>/pom.xml, so each alias takes an optional [dir] argument (e.g. mcist [dir] builds dir/pom.xml)
    mvn_

    # mvn clean install
    mci

    # mvn clean verify
    mcv

    # mvn clean package
    mcp

    # mvn clean compile
    mcc

    # mvn clean test-compile
    mctc

    # mvn clean test
    mct

    # mvn clean install -DskipTests
    mcist

    # mvn clean package -DskipTests
    mcpst

    # mvn install
    mi

    # mvn verify
    mve

    # mvn package
    mp

    # mvn compile
    mc

    # mvn test-compile
    mtc

    # mvn test
    mt

    # mvn install -DskipTests
    mist

    # mvn package -DskipTests
    mpst

    # mvn spring-boot:run, optionally with profile
    msbr <profile> [more maven args...]

    # mvn spring-boot:test-run, optionally with profile
    msbtr <profile> [more maven args...]

    # mvn wrapper:wrapper -Dmaven=<version>
    mw <version>

    # launch compiled class using maven exec plugin, pass term matching main class as first argument and arguments to main class as subsequent ones
    mej

    # launch all compiled class using maven exec plugin, pass term matching main class as first argument and arguments to main class as subsequent ones
    meja

    # launch all compiled class using maven exec plugin, pass arguments to main classes as subsequent ones
    mejaa

    # mvn versions:display-plugin-updates
    mvdpu

    # display latest (non beta) version of maven plugin
    mvn-latest-plugin-version <plugin>

### MCP
    # npx @modelcontextprotocol/inspector
    mcp-inspector

### OPENSSL
    # generate a CA certificate and an encrypted private key (openssl prompts for the passphrase), optionally limited to the given names
    openssl-generate-certificate <name> <subject> [name-constraints]

    # generate a server certificate and private key signed by the CA
    openssl-generate-server-certificate-signed-by-ca <ca-cert> <ca-key> <name> <subject> <alt-names>

    # display a certificate
    openssl-display-certificate <certificate>

### PNPM
    # npm install --location=global pnpm
    pnpm-install-via-npm

    # pnpm
    p

    # pnpm install
    pi

    # pnpm add <package>
    pa

### PYTHON
    # create virtual environment
    pyec

    # activate virtual environment
    pyea

    # create virtual environment and activate it
    pyeca

    # pip install from requirements.txt
    pii

### RENAME
    # rename files in a current directory based on a regex pattern and replacement
    rename-files

    # rename files in a current directory based on a regex pattern and replacement
    rename-files-using-sed

### SHELL
    # exit
    e

### SVM
    # download soft-ver-man
    svmd

### VAGRANT
    # vagrant destroy -f
    vdf

    # vagrant up --provision
    vup

    # vagrant ssh
    vssh

