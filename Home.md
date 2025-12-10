## Table of Contents

1. [Final Artifact Links](#final-artifact-links)  
   - [Final Abstract with Project Title and Team Member Names](#final-abstract-with-project-title-and-team-member-names)  
   - [Final Poster](#final-poster)  
   - [Lightning Talk](#lightning-talk)  
   - [Project Management](#project-management)  
   - [Final Demo Video](#final-demo-video)

2. [Requirements](#requirements)  
   - [Key User Stories](#key-user-stories)  
   - [Requirements Analysis Artifact](#requirements-analysis-artifact)

3. [Scope Adjustments](#scope-adjustments)

4. [Risks](#risks)

5. [Design](#design)  
   - [Design Narrative](#design-narrative)  
   - [Design Diagrams](#design-diagrams)

6. [Implementation](#implementation)  
   - [Development Environment](#development-environment)  
   - [Implementation Challenges](#implementation-challenges)  
   - [Code Samples](#code-samples)  
   - [User Interface](#user-interface)

7. [Testing](#testing)  
   - [Test Scenarios](#test-scenarios)  
   - [Alpha Test Results](#alpha-test-results)  
   - [Known Issues](#known-issues)

8. [Future Plans for the Project](#future-plans-for-the-project)

9. [Project Retrospective](#project-retrospective)  
   - [Reflection](#reflection)  
   - [Curriculum](#curriculum)  
   - [Advice](#advice)

## Final Artifact Links

### Final Abstract with Project Title and Team Member Names
Project Name: OpenCourt

Project Members: Brendan Quigley, Colin Hegarty, Tyler Heckel

Project Abstract:
All across Villanova, there are several basketball courts available for use. However, one common pitfall among students on campus is knowing when a particular court is available. Our solution for this problem is OpenCourt! OpenCourt is a mobile application that displays the current status of each court on campus. This provides students with a good idea of which are worth traveling to, saving them the hassle of having to wait to play. To collect data for this project, crowdsourcing is key. Essentially, when someone arrives at a court, they need to "check in," which updates the court's status on the app.

Primary Features of the Application:

-Fully functional on mobile devices.

-A log-in screen that connects to Firebase, saving user information.

-An interactive map page that displays the locations of each court on campus.

-Distinct "check in" pages for each court.

-A user-specific profile page.

-Specified chat rooms for each distinct court.

-Direct messaging between users.

-Group chat messaging between users.

-A fully functional friends list.

-Activity tracker for friends.

-Weather tracker relative to user location.

-Tracking each user’s relative distance from a court (in miles and minutes).

-Onboarding process for new users.

### Final Poster
Here is the link to our final poster:

https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/main/poster/OpenCourtPoster.jpg

### Lightning Talk
Here is the link to our lightning talk slides: 

https://github.com/CSC4790-Fall2025-Org/final-presentation-2025/blob/main/lightning-talk/OpenCourt%20Lightning%20Talk%20Final.pptx

### Project Management
Here is the link to our Trello board:

https://trello.com/b/IxpEgLWl/team3-opencourt

### Final Demo Video
Here is the link to our final demo video:
https://villanova-my.sharepoint.com/personal/koberm01_villanova_edu/_layouts/15/onedrive.aspx?CT=1765329898775&OR=OWA%2DNT%2DMail&CID=82c35200%2De44b%2D5c48%2Da8d6%2D06eab72a3782&e=5%3Ae908678253d94a06808acf71d577b916&sharingv2=true&fromShare=true&at=9&id=%2Fpersonal%2Fkoberm01%5Fvillanova%5Fedu%2FDocuments%2F2025%20Senior%20Projects%2F7%2DOpenCourt&FolderCTID=0x012000B70BE31F53831540A470AE4DBB616FA0&view=0

## Requirements

### Key User Stories

| User Story | Status |
|------------|--------|
| As someone who wishes to make new friends, I want OpenCourt’s in app “friend system” to allow me to meet new people and interact with those who are interested in playing pickup basketball in the community. | Completed |
| As a club leader at Villanova, I want OpenCourt to allow me to send messages to the people on my “friend list,” so that I can share the club’s schedule and communicate which court we will be meeting on. | Completed|
| As a basketball player, I want OpenCourt to frequently provide accurate updates on the basketball court's activity so that I know whether or not I should go there. | Completed (Shallow Trench)|
| As a user of OpenCourt, I want an app that offers a user friendly and easy to use interface so that I can quickly identify which basketball court I should play on. | Completed |
| As an administrator at Villanova, I want OpenCourt to adequately protect the privacy of the users through a user identification process using Villanova ID, so that there is safety throughout the campus. | Completed|


### Requirements Analysis Artifact
This was the written documentation that addressed the changes we hoped to make from CSC 4700:

"Since we are continuing our project from CSC 4700, we had a solid baseline. However, after reviewing our final presentation from that semester, we came up with multiple areas of potential improvement. Primarily, we want to alter our tech stack by moving from Flutter to React Native. We believe doing this will give us a bit more flexibility with mobile app development. Next, we want to clean up the UI of our application. This will make the app look better and more approachable. Also, we want to connect our "player-tracker" to Firebase, so we can track users at a deeper level. Final implementations include a profile page, and a community tab to promote user interaction within the app."


## Scope Adjustments
Over the course of the semester, the scope of our project evolved several times. Fortunately, it evolved in a positive manner, meaning we were able to tack on several components to our project. Primarily, we shifted from Flutter to React Native. We believed that this switch would give us much more flexibility and would be easier for the users to access. Next, we added a DM/group chat messaging system. Initially, we believed that implementing this feature would be far too difficult. However, we were able to find a way to put in into our app seamlessly. This addition will boost user interaction, which is a primary tenet of our app.


## Risks
| Risk One (Scheduling) | Risk Two (Business)| Risk Three (Technical)|
|----------|----------|------------|
| Will the app be able to be released on time? We are hoping to release the application before the semester ends so that we can build a user pool. | How will OpenCourt gain traction on campus? If we have trouble finding users what steps can we take? | Do we currently have access to the schedule of events on campus? Without access to this it would be tough to verify the accuracy of the courts availability. |



## Design

### Design Narrative
In our design diagram, you can easily see the general layout of our application. First, we have the Login page which allows users to easily get into our app by entering their specific information. Then we have the Home page, which contains a widget displaying useful information for the users. On the bottom of this page there is a navigation bar, which allows users to flip between pages very easily. Moving on, we have the Settings and Profile pages. In our actual app, we decided to merge these two pages together since it made logical sense. On the combined page, users can display distinct information about themselves like their position, favorite team, a bio, and grade level. There is also a log-out button that allows them to leave the app. Next to the Profile page we have the Map page. This displays each marked court on Villanova's campus, with a sliding navigation bar doing the same on the bottom of the screen. By clicking on one of these courts, users can either enter the court chat room or check into the court. Finally, we have the Friend page which allows users to connect easily. This page displays each players unique friend list and also allows them to search for others easily.

One component missing from this diagram is the Messaging page. This allows users to either create DMs or group chats, and demonstrates the same functionality as the court chats. 

### Design Diagrams
<img src="https://raw.githubusercontent.com/Chegarty123/SEOpenCourtFinal/main/designDiagram.jpg" width="750px" />


## Implementation

### Development Environment
For our project, we utilized several helpful technologies...

-Primarily, we utilized Firebase to store all sorts of data revolving around the app. This includes user account information, court check-ins, court chat logs, and user messages. 

-We used ExpoGo to run the app on our phones while testing.

-We all coded the project using Visual Studio Code.

-All of the pages of our app were coded using JavaScript. 

-For our map page, we pulled from the Google Maps API. Additionally, we pulled from the Tenor API for our GIFs.

-We used React Native to build our app. 

### Implementation Challenges
In general, the toughest implementation challenge we faced was moving our project from Flutter to React Native. Since the first version of our app was fully functional with Flutter, many of its components were broken after the switch. So, we essentially had to "start over," and re-implement each pre-existing component of our app. Additionally, during the switch from Flutter to React Native, we had to download and navigate all sorts of packages. At times this process was a bit frustrating, but we were able to figure it out after a lot of troubleshooting. This just meant there were many large pushes to our GitHub.

In addition to the switch from Flutter to React Native, there were times where we had some trouble implementing specific features. For example, we had a bit of trouble getting some components of the chat page to work, like searching for GIFs. Since we had to pull from the API, this step took a bit of extra attention. Additionally, we had some trouble implementing user badges. This feature required us to create the design for each badge and then add it to each users profile, as appropriate.  

### Code Samples

First, we have the fix to our GIF issue. This allows users to post their GIFs in DMs and group chats.

```javascript
const handleSearchGifs = async () => {
  if (!gifSearch.trim()) {
    setGifResults([]);
    return;
  }
  setGifLoading(true);
  try {
    const results = await searchGifs(gifSearch.trim(), 25);
    setGifResults(results);
  } catch (err) {
    console.log("Error fetching GIFs:", err);
  } finally {
    setGifLoading(false);
  }
};
```

Next, we have the code that appropriately assigns badges to user profiles.

```javascript
const joinDate = new Date(data.memberSince || memberSince);

if (joinDate <= new Date("2025-10-12") && !earnedBadges.includes("Co-Founder")) {
  earnedBadges.push("Co-Founder");
}
const today = new Date();
const tomorrow = new Date(today);
tomorrow.setDate(today.getDate() + 1);

if (joinDate <= tomorrow && !earnedBadges.includes("Alpha")) {
  earnedBadges.push("Alpha");
}
```

### User Interface
<img src="https://raw.githubusercontent.com/Chegarty123/SEOpenCourtFinal/main/homeScreen.jpg" width="150px" />
<img src="https://raw.githubusercontent.com/Chegarty123/SEOpenCourtFinal/main/mapScreen.jpg" width="150px" />
<img src="https://raw.githubusercontent.com/Chegarty123/SEOpenCourtFinal/main/friendList.jpg" width="150px" />
<img src="https://raw.githubusercontent.com/Chegarty123/SEOpenCourtFinal/main/profilePage.jpg" width="150px" />



## Testing

### Test Scenarios

In order to pass a test, each scenario has to correctly run at least twice by the end of the release.

| Scenario  | Release One | Release Two | Release Three - 10/27/25 | Release Three - 11/3/25 | Release Three - 11/10/25 | Release Three - 11/16/25 |
| -------- | ------------ | ------------ | ------------------------- | ------------------ | ------------------ | ----------------- |
| Test 1: User creates an account, and the account details are added to the Firebase. | PASS | PASS | PASS  | PASS  | PASS  | PASS  |
| Test 2: The user logs in with their created account details, and sees the homepage. | PASS | PASS | PASS  | PASS  | PASS  | PASS  |
| Test 3: The user navigates through screens using the bottom window bar. | PASS | PASS | PASS  | PASS  | PASS | PASS  |
| Test 4: User is able to interact with the map, located on the Map page. | PASS | PASS | PASS  | PASS  | PASS | PASS  |
| Test 5: The user effectively logs out of the application using the "logout" button. | PASS | PASS | PASS  | PASS  | PASS  | PASS  |
| Test 6: The user navigates to a court check-in page. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 7: The user can type in chat. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 8: The user can read other peoples messages in chat. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 9: The user can find their current location on the map. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 10: The user navigates to a court check in page. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 11: User information is saved on profile page and persists between log-ins. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |

### Alpha Test Results

| Alpha Tester One: | Alpha Tester Two: | Alpha Tester Three: |
| ------------- | ------------- | ------------- |
| Name: Kenny Jorge | Name: George Georgelis | Name: Emmett Shea | 
| Time Spent on App: 90 minutes | Time Spent on App: 15 minutes | Time Spent on App: 30 minutes| 
| Feedback: As someone who plays basketball on campus, Kenny liked the idea behind the app. After using it, he suggested "dark mode," specific GIFs for chat, and the ability to react to chat messages. These changes would give the app a greater "social media" feel, which would align with the interests of our target audience. | Feedback: George also thought the idea behind our application was very interesting and useful. He suggested adding a feature that listed a users walking distance (in minutes) in relation to each court. This would add another piece of information for each user to consider when traveling to a court. | Feedback: Emmett liked the community aspect of our app. Specifically, he enjoyed the friend list and the user messaging. He suggested the creation of group chats for multiple users. This would bring the community closer together, and also help in the coordination of runs. Also, he said that when we are ready to deploy our app, we should post on social media and spread around QR codes for our app. This would get our name out there and hopefully recruit some of our early users. | 
| How We Will Address It: To address his comments, we made our app "dark mode," since it appears easier on the eyes that way. Also, we have GIFs and chat reactions added. This gives the app a greater social media feel, and also makes it nicer to look at. | How We Will Address It: We added the walking distance (in minutes) next to each court. This gives users a rough idea of how far each court it from their current location. | How We Will Address It: We added the ability to create group chats within the direct messaging page. To do this, there's a button that leads to a pop-up, allowing users to create a group chat. Also, in terms of marketing, we are going to follow Emmett's suggestions by spreading QR codes around campus and promoting it on numerous social media applications. We hope that this will allow us to create our initial baseline of users, who will hopefully spread word about the app to their friends.  | 

### Known Issues

During our testing, we never came across any specific bugs that we had to list as issues. Usually, when we came across an issue while personally testing, we would fix it immediately. 

## Future Plans for the Project
In the future, we hope to release OpenCourt to the general public. All three of us hope to continue working on this app since it's something that we're all passionate about. However, before releasing it we want to implement a few additional features:

-Restrict court log-ins by a user's distance from court.

-Potential user-court submissions.

-Branch out from Villanova's campus.

-Additional achievements for playing.

-Player stat tracking.

-Profile banners that can be earned as incentives. 


## Project Retrospective

### Reflection

Our group was able to collaborate and work together well, keeping within our scope and core ideas. We felt our chemistry helped us to succeed and complete tasks with the highest efficiency possible. We were able to complete every main aspect of our app that we envisioned in the beginning. Together as a team, we were also able to come up with countless ideas for what we wanted to do with the app in the future. Some improvements with our approach include more in-person meetings, as well as better organization of code in the beginning, so that it does not affect us later in the project. We had all of our code for our screens in our app.js file for the first quarter of the semester, which made things confusing and hard to find. Eventually, this was changed, and everything was organized and separated to make navigation of the codebase easier and more efficient. We also learned some invaluable lessons while working together this semester. It is okay to pivot and change the approach of a project, even if you have a stable base. Our project was originally a web app built with Flutter, but to reach the future of the project we envisioned, we decided it was best to switch to an application built with React. We also found that open communication and sprint planning are a necessity, which helped us to stay on track.        

### Curriculum

The topics we found most useful for our project were software engineering for our general practice. This helped us familiarize ourselves with agile fundamentals. Platform-based computing was also a big help, for we used react native, which gave us a great foundation that we could use in this project. We would recommend more topics on database management, as a lot of the projects included large databases.   

### Advice

We really only have one large piece of advice. Do something that you are truly interested in and passionate about. Midway through the semester, our productivity skyrocketed due to how much fun we were having creating the app. We were passionate about it, for it felt like more of a hobby than a task for a class.    

# Old stuff

### Abstract:

All across Villanova, there are several basketball courts available for use. However, one common pitfall among students on campus is knowing when a particular court is available. Our solution for this problem is OpenCourt! OpenCourt is an application that displays the current status of each court on campus. This provides students with a good idea of which are worth traveling to, saving them the hassle of having to wait to play. To collect data for this project, crowdsourcing is key. Essentially, when someone arrives at a court, they need to "check in," which updates the courts status on the app.

Some features of the application

-Fully functional on mobile devices.

-A log-in screen that connects to a database, saving user information.

-An interactive map displaying the locations of each court on campus.

-A user-specific profile page.

-Specific "check in" pages for each court.

-Specified chat rooms for each distinct court.

-Direct messaging between users.

-A fully functional friends list.

### Note: This abstract was reviewed on 11/16/2025 and is consistent with the progress being made.

### Adjustments from CSC 4700:

Since we are continuing our project from CSC 4700, we had a solid baseline. However, after reviewing our final presentation from that semester, we came up with multiple areas of potential improvement. Primarily, we want to alter our tech stack by moving from Flutter to React Native. We believe doing this will give us a bit more flexibility with mobile app development. Next, we want to clean up the UI of our application. This will make the app look better and more approachable. Also, we want to connect our "player-tracker" to Firebase, so we can track users at a deeper level. Final implementations include a profile page, and a community tab to promote user interaction within the app.

### Team Ground Rules:

-Open communication in person and through text.

-Reasonable response time (within the day).

-Meet at library to work on project.

-Make sure to communicate if you can't make it to a meeting.

-To make decisions, we have to come to an agreement as a group.

-Overcome conflict by talking things out together.

-Every member has to do their portion of the workload.

### Test Scenarios:

In order to pass a test, each scenario has to correctly run at least twice by the end of the release.

| Scenario  | Release One | Release Two | Release Three - 10/27/25 | Release Three - 11/3/25 | Release Three - 11/10/25 | Release Three - 11/16/25 |
| -------- | ------------ | ------------ | ------------------------- | ------------------ | ------------------ | ----------------- |
| Test 1: User creates an account, and the account details are added to the Firebase. | PASS | PASS | PASS  | PASS  | PASS  | PASS  |
| Test 2: The user logs in with their created account details, and sees the homepage. | PASS | PASS | PASS  | PASS  | PASS  | PASS  |
| Test 3: The user navigates through screens using the bottom window bar. | PASS | PASS | PASS  | PASS  | PASS | PASS  |
| Test 4: User is able to interact with the map, located on the Map page. | PASS | PASS | PASS  | PASS  | PASS | PASS  |
| Test 5: The user effectively logs out of the application using the "logout" button. | PASS | PASS | PASS  | PASS  | PASS  | PASS  |
| Test 6: The user navigates to a court check-in page. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 7: The user can type in chat. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 8: The user can read other peoples messages in chat. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 9: The user can find their current location on the map. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 10: The user navigates to a court check in page. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |
| Test 11: User information is saved on profile page and persists between log-ins. | Not yet implemented | Not yet implemented | PASS  | PASS  | PASS  | PASS  |



### Meeting Log:


This is to document out of class meetings.

| Date       | Attendance                     | Duration              | Summary                                                                                                                                                      |
|-------------|--------------------------------|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 9/6/2025    | Brendan, Colin, Tyler          | 1 hour – On Campus     | We moved our tech stack from Flutter to React Native.                                                                                                       |
| 9/12/2025   | Brendan, Colin, Tyler          | 2.5 hours – On Campus  | We started creating our app. This includes creating the distinct pages, adding Firebase user authentication, and linking the map API.                       |
| 9/26/2025   | Brendan, Colin, Tyler          | 2 hours – On Campus    | We made substantial progress for our next release. This included changes to the map page, profile page, and more.                                           |
| 10/5/2025   | Brendan, Colin, Tyler          | 3 hours – On Campus    | We made our final changes for release two. This includes updates to the profile page, map page, and home screen. Also, we connected each user profile to Firebase, so it would save correctly. |
| 11/6/2025   | Brendan, Colin, Tyler          | 2.5 hours – On Campus    | During this meeting we made a number of changes to our app. We added a Friend List and completely updated the UI. |
| 11/8/2025   | Brendan, Colin, Tyler          | 2 hours – On Campus    | Changes to user profiles and DMs. |



### Release Retrospectives:

| Release One | Release Two | Release Three |
| ------------- | ------------- | ------------- |
| For this release, we all communicated pretty well and made a good amount of progress. We essentially shifted our tech stack and created the baseline for our entire project. One thing that we could do better is starting earlier in the release timeline, so we can maximize each time period. For the next release, we want to fill out our app. We will accomplish this by adding information to each page and making it look nice.| For this past release, we did a good job of communicating and splitting up the work evenly. This allowed us to all work at our own pace and distribute the work in a way that was optimal for everyone. For the next release we should work on organizing our code and continuing to meet earlier in the process. | This was definitely our most productive release to date. We completely revamped our UI, making the home screen look much cleaner. Additionally, we added numerous new components to our app. This includes fully functional chat rooms, revamped profiles (including badges), friends lists, DMs, onboarding for new users, and much more. We were successful this release because we met early on, and very often. | 

### Alpha Testing:

| Alpha Tester One: | Alpha Tester Two: | Alpha Tester Three: |
| ------------- | ------------- | ------------- |
| Name: Kenny Jorge | Name: George Georgelis | Name: Emmett Shea | 
| Time Spent on App: 90 minutes | Time Spent on App: 15 minutes | Time Spent on App: 30 minutes| 
| Feedback: As someone who plays basketball on campus, Kenny liked the idea behind the app. After using it, he suggested "dark mode," specific GIFs for chat, and the ability to react to chat messages. These changes would give the app a greater "social media" feel, which would align with the interests of our target audience. | Feedback: George also thought the idea behind our application was very interesting and useful. He suggested adding a feature that listed a users walking distance (in minutes) in relation to each court. This would add another piece of information for each user to consider when traveling to a court. | Feedback: Emmett liked the community aspect of our app. Specifically, he enjoyed the friend list and the user messaging. He suggested the creation of group chats for multiple users. This would bring the community closer together, and also help in the coordination of runs. Also, he said that when we are ready to deploy our app, we should post on social media and spread around QR codes for our app. This would get our name out there and hopefully recruit some of our early users. | 
| How We Will Address It: To address his comments, we made our app "dark mode," since it appears easier on the eyes that way. Also, we have GIFs and chat reactions added. This gives the app a greater social media feel, and also makes it nicer to look at. | How We Will Address It: We added the walking distance (in minutes) next to each court. This gives users a rough idea of how far each court it from their current location. | How We Will Address It: We added the ability to create group chats within the direct messaging page. To do this, there's a button that leads to a pop-up, allowing users to create a group chat. Also, in terms of marketing, we are going to follow Emmett's suggestions by spreading QR codes around campus and promoting it on numerous social media applications. We hope that this will allow us to create our initial baseline of users, who will hopefully spread word about the app to their friends.  | 

### Defects:
-Currently, we have no specific defects that we are working on. If any specific defects arise, we will add them as "Issues" within the repository.

### AI Notice:
-We utilized AI for guidance in connecting parts of our application to databases, and for debugging purposes.

-Used AI to help connect user profile data to Firebase.

-Used AI to help set up chat rooms and personal DMs. Also, integrating profile components. 