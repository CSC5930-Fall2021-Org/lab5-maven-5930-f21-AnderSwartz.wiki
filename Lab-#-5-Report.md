Part A:

15. 
At the beginning of the pom.xml file, there is the outer-most data which contains the 4 different identifiers modelVersion, groupdId, artifactId, and version, all pertaining to the Project. Within the Project, there is a properties element, which contains info about which compiler and UTF is being used. There is also a build element, which contains many different plugins, each having an artificatID and version, and sometimes configurations, executions, and goals within the executions. Inside the Project, there are is also a dependencies element, which holds groupdId, artifactId, version, and scope. 

Part B:

2. After selecting Maven Clean, many INFO lines outputted to the console, which all had a "Downloading from: " and then a link to the https://repo.maven.apache. At the end, it deleted C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\target. Finally, it showed BUILD SUCCESS as well as the time elapsed during runtime. 

Note to grader: I forgot to copy and paste the Maven Clean console output until after I had run Maven Build, which is why the following console output is different than the very first time I had run Maven Clean (which is described above).

[INFO] Scanning for projects...

[INFO] 

[INFO] ------------------------< edu.studio:maven-lab >------------------------

[INFO] Building maven-lab 0.0.1-SNAPSHOT

[INFO] --------------------------------[ jar ]---------------------------------

[INFO] 

[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---

[INFO] Deleting C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\target

[INFO] ------------------------------------------------------------------------

[INFO] BUILD SUCCESS

[INFO] ------------------------------------------------------------------------

[INFO] Total time:  0.369 s

[INFO] Finished at: 2021-10-26T13:26:12-04:00

[INFO] ----------------------------------------------

I noticed that running Maven Clean after having run Maven Build deleted the target folder that had contained the compiled class after building.

3. a) After Maven Build, at the end of output to the console, it read BUILD SUCCESSFUL again. 

   b) According to the output on console, any .class files are in C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\target\classes.

   c) There was 1 compiled class (ConsoleApp.class) and 0 test classes. This is to be expected because we built the code by creating a compiled version of it, rather than testing any of it. 

   d) The following is output after Maven Build:

[INFO] Scanning for projects...

[INFO] 

[INFO] ------------------------< edu.studio:maven-lab >------------------------

[INFO] Building maven-lab 0.0.1-SNAPSHOT

[INFO] --------------------------------[ jar ]---------------------------------

[INFO] 

[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ maven-lab ---

[INFO] Deleting C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\target

[INFO] 

[INFO] --- maven-resources-plugin:2.6:resources (default-resources) @ maven-lab ---

[INFO] Using 'UTF-8' encoding to copy filtered resources.

[INFO] skip non existing resourceDirectory C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\src\main\resources

[INFO] 

[INFO] --- maven-compiler-plugin:3.1:compile (default-compile) @ maven-lab ---

[INFO] Changes detected - recompiling the module!

[INFO] Compiling 1 source file to C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\target\classes

[INFO] ------------------------------------------------------------------------

[INFO] BUILD SUCCESS

[INFO] ------------------------------------------------------------------------

[INFO] Total time:  1.676 s

[INFO] Finished at: 2021-10-26T13:21:53-04:00

[INFO] -----------------------------------------------

4. Running Clean after Build -- as noticed before -- will delete the target folder and the contents within it that previously contained the compiled class. I had this folder open in File Explorer and a pop-up states that the folder was no longer accessible. Again, this makes sense because cleaning the code is akin to starting from scratch. 

5. 
a) After running Maven Test, a new compiled class Sample.Test.class was created and stored in  C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\target\test-classes

b) The console output stated that the test passed.

c) The only test that ran was edu.studio.sample.SampleTest

d) The plugins that were used were 
maven-resources-plugin:2.6:resources
maven-compiler-plugin:3.1:compile
maven-resources-plugin:2.6:testResources
maven-compiler-plugin:3.1:testCompile
maven-surefire-plugin:2.22.2:test

6. 

   a) The final output of running Maven Build with "clean package" as arguments is:

[INFO] Building jar: C:\gitRepos\lab5-maven-5930-f21-AnderSwartz\target\maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar

[INFO] ------------------------------------------------------------------------

[INFO] BUILD SUCCESS

[INFO] ------------------------------------------------------------------------

[INFO] Total time:  15.003 s

[INFO] Finished at: 2021-10-26T13:51:32-04:00

[INFO] ------------------------------------------------------------------------

   b) The new plugin used to package the final output was jar:
maven-jar-plugin:2.4:jar 

   c) The jar-with-dependencies folder contains an edu folder which eventually leads to the compiled class ConsoleApp.class. This makes sense because the packaged version should have a compiled class so that the end-user does not need to compile it themselves. The jar-with-dependencies folder also included a META-INF folder that stores the pom, which makes sense because the pom is necessary for the dependencies.

7. After getting it to run in my command line prompt, it printed Hello Maven and then a new line.

8. I learned many foundational aspects of Maven, such as all the different types of information that are stored in a pom and why it is useful, as well as the basic configurations that Maven uses, such as clean, compile, and package. Since I had to redo a few parts of the lab, I became comfortable and learned to appreciate how quickly Maven is at packaging a version of a project that is ready to be deployed and used very conveniently. I don't have any suggestions for this lab besides maybe emphasizing to make sure the command in 7 is copied correctly. 

