After setting up my Jenkins account and creating a project in Jenkins and linking it to my lab5 repo, I was able to successfully build the project. Here is a picture of the console output from within Jenkins:
https://drive.google.com/file/d/1aSNHyAKsxJaoGofFqHYYNhUq_sggh-H7/view?usp=sharing

Additionally, in my own command prompt I was able to run the .jar-with-dependencies that was created from the new build from Jenkins, which is shown here:
https://drive.google.com/file/d/1IyTB-8DQeYcH8HwhMU22hiRQGBKHSYl5/view?usp=sharing

I chose to try adding GitHub push integration to my lab5 repo. I didn't quite understand what this meant at first, but I slowly realized that this meant that a new build of my project should be created after each push. This required downloading ngrok, 
which is a reverse proxy. This means that it forwards user/web browser requests to web servers. This is necessary for push integration in order to forward a push request to the Jenkins web server so that it can create another build of the project the GitHub project receives a push. 
This is what ngrok looks like once I configured the webhook given at the URL from ngrok with this GitHub repo. 
https://drive.google.com/file/d/1jNWI5ORPlfiwn1fxYrKREkqNB82nnrzb/view?usp=sharing
Here is a screenshot of the GitHub repo showing the webhook working:
https://drive.google.com/file/d/1nvVau6kUFb3Zkh78IT7a_SRn25LKq7yh/view?usp=sharing
After enabling the GitHub hook trigger for GITScm polling option in Jenkins, I was ready to test whether pushing to this repo really made another build of the project in Jenkins. Although I could see that the GitHub Hook Log showed that Jenkins was being notified that something was pushed to the GitHub, Jenkins did not build a new project. With the help of Ms. O, I realized that this was because I was pushing to dev and I needed to push to main. After pushing a commit to main, Jenkins automatically created a build, show below:
https://drive.google.com/file/d/1CvsVfIJlRJPYm0WgUZSMIuyvSbHPBnol/view?usp=sharing





