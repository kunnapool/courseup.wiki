# Milestone 3
### Kunal Kapoor - github.com/kunnapool
### Ivan Denyssevych - github.com/doorstepalligator
### Shay Van Pelt - github.com/ShayVanPelt
### https://github.com/kunnapool/courseup


## Introduction

The project we have chosen is the frontend website for Courseup by Vikelabs [1]. This is a website designed to facilitate the process of finding and planning your schedule for the University of Victoria. This project is a React-based website [2] that allows the student to see courses that are taught at Uvic and displays their description. It also has a feature in which the user can add these courses to a timetable in order to plan their studies. To add to this, Courseup also provides a “Booklist” tab which shows all the textbooks that would be used by the course. All of this info, and other details such as a visual bar that shows class capacity are displayed within the app, allowing the user to experience a much more fluid and appealing method to plan their degrees than what Uvic currently offers.
  
## Selected Issues
  
### Instructor Ratings - Joint Responsibility 
  
The issue we came across is that though Courseup is very informative; showing descriptions of the courses; instructor names; and dates; it did not have any way to describe the quality of the course. When registering for a course, knowing the quality of instruction beforehand is a crucial determinant for many students. We decided that there must be some way to tackle this issue, and considering that such a feature requires front end and back end work - all three team members took joint responsibility for this task.

### Implementation
  
To create the desired feature, all three group members met up in brainstorming sessions to discuss and decide on the best way for it to be implemented. After some time we concluded that there are three ways in which a quality rating system can be established. Our first idea was a review forum where students can post reviews and threads about the course such as in Reddit [3]. Our second idea was to establish a rating system where students who have taken the course before can add a rating to each course/professor . The third and final idea was to take the existing information available on ratemyprofessors.com [4] and add the average value into the course description. After comparing these three methods, we decided that going with the third strategy was ideal for these reasons:

-Ratemyprofessors.com has their own pre-existing data storage.   
-Ratemyprofessors.com has been around for much longer therefore the data they have is more accurate.  
-Ratemyprofessors.com has data on schools around the world allowing possibility for expansion to other schools in the future.  

Next, we drew up a prototype on how we would like the ratings to appear on the website, shown in Figure 1.0

![Screenshot 2022-04-18 221145](https://user-images.githubusercontent.com/86858743/163924522-29cc5f5d-0724-41f7-9540-d53320c30cf1.png)

Figure 1.0: Prototype of what the feature should look like

Next, we came up with a plan to implement this prototype. We began by searching the internet for any ratemyprofessors node modules we could use for making api calls to their website. We found a couple solutions, but they were outdated and after doing some further research we realized that they no longer worked. Therefore, we devised a solution that involved “scraping” the website using the cross-fetch npm module [5] to get the HTML version of the page and grabbing the avgRating by Regex string matching. This involved making calls to the ratemyprofessors website by using the school id (sId - found by inspecting the URL when using the website normally) for UVic and adding the appropriate parameters for the professor of the selected course. This would return data about the course quality. Kunal took charge of this portion of the implementation. Next we needed to display this information on the Courseup site as we designed in the prototype. We then implemented a new table column for ratings and added logic that displays the data from the api call to ratemyprofessors. Ivan and Shay handled this portion of the feature. Also, we created github issues and used refactoring branches with branch protection during the course of the project. The results of this feature are shown in figures 2 -4 In the testing section below.

## Test
  
To test this feature, we decided that manually testing would be the most time-efficient and effective way to ensure it was working and that automated testing would be out of scope for the purposes of this assignment.  Figures 2 - 4 below shows that our implementation of the feature is working as intended. The first two examples were chosen at random, whereas for the last example we had to find a class taught by an instructor without a ratemyprofessor.com [4] rating. We tested both, the happy path and the path where a value does not exist.

![Screenshot 2022-04-18 221133](https://user-images.githubusercontent.com/86858743/163924548-97866967-9585-4dcd-ac06-5b547e5b6571.png)

Figure 2.0: Rating scraped from ratemyprofessors.com [4]

![Screenshot 2022-04-18 221121](https://user-images.githubusercontent.com/86858743/163924575-6548c53e-6812-4cf7-97a1-d21cbdc4c3f9.png)

Figure 3.0: Rating scraped from ratemyprofessors.com [4]

![Screenshot 2022-04-18 221109](https://user-images.githubusercontent.com/86858743/163924594-7896eec4-2a5f-4a99-913d-cd15f01a25e9.png)

Figure 4.0: ratemyprofessors.com [4] had no entry for this instructor

## Team Work Log

![Screenshot 2022-04-18 221044](https://user-images.githubusercontent.com/86858743/163924620-23b334b4-df86-4076-ba38-f267d6b70054.png)


## References
  
[1] Courseup: https://courseup.vikelabs.ca/   
[2] React:https://reactjs.org/  
[3] Reddit: https://www.reddit.com/  
[4] RateMyProfessors: https://www.ratemyprofessors.com/ 
[5] cross-fetch: https://www.npmjs.com/package/cross-fetch  

