It runs okay with the build (Except minor UI issues with text overlapping other area and "Start" button being super small. I've attached the screenshot for references.

![Start Screen](https://user-images.githubusercontent.com/29174026/80335823-21552200-8875-11ea-9f66-44ae5ebdb3a6.png)

![Data Screen](https://user-images.githubusercontent.com/29174026/80335821-2023f500-8875-11ea-9621-4027587417dc.png)

For those who want to build it for themselves:
1. Install java `sudo apt install open-jdk open-jre` (minecraft auto installs them so if you have minecraft you are good to go)
2. Install javafx `sudo apt install openjfx`
3. Get the latest gradle. DO NOT USE THE REPOSITORY VERSION. It fails on step 5.
> Here is a quick tutorial on how to do that: https://linuxize.com/post/how-to-install-gradle-on-ubuntu-18-04/ (Instead of version 5.0 on the tutorial, use 6.3 [replace every 5.0 on that tutorial with 6.3]
4. Clone the repo, go to that folder, ~~switch to dev branch `git checkout development`~~ and run `chmod +x ./gradlew`

> Edit: You dont need to switch to that branch, its already merged to master.

5. You apparently need to run a wrapper: `gradle wrapper`
6. After its done, build using: `./gradlew build` 
7. You can run the built file: `./gradlew run`

Posted by A4D4R