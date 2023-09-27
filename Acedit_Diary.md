## Day 6: 
Monday 26th September 2023

### Morning Standup:
* Reviewed our accomplishments from the previous afternoon.
* Conducted a review of the Trello board, updating the status of tickets.
* Went through pull requests and merge requests, with a particular focus on the view --> posts --> index.html.erb.

### Afternoon Check in:
* Assessed our progress and the overall appearance of the website on Render.
* Recognised the necessity of clearing the Render database before deployment, a task handled by Nayan.
> Claire Meeting Recap:
* Engaged in a discussion with Claire, leading to the consensus that we should create a visual representation of the MVC model tailored to our project on Rails.
* This visual representation will serve as a guide for tracking how requests flow through the model.


## Day 6: 
Monday 25th September 2023

### Morning standup 

>  We started the day discussing and allocating the trello board tickets/tasks ensuring that:
> >  we are working individually on tasks that do not depend on each-other completion, and  
> > prioritising them in case they are prerequisite to other tickets/tasks.

We all were assigned two tickets each mainly to refine our frond end appearance/design and make sure they are integrated to the app's behaviour and function as expected.
In particular:
> * Ani, was focused on two tickets:
> > "Frontend sign in", tasked to modify new.html in sessions folder; and
> > create  'delete' and 'modify' buttons where 'Users' could access and modify their own posts.

> * Jenny was focused on two tickets:
> > 'Frontend homepage', tasked to modify the homepage's Controller + View + Route.
> > 'Posts show the date they were posted', tasked to make sure the date and time show on each post-box (adding date to model and database).

> * Nayan was focused on two tickets:
> > 'Frontend /posts/new page', tasked to modify the posts' new page according to the app's diagram design/design;
> > 'Frontend /username page', tasked to modify the username page respecting the app's diagram/design.

> * Michaela was focused on two tickets:
> > 'Posts show who created the post', tasked to add user_id to the posts database and model;
> > 'Frontend sign up', tasked to modify the sign up page respecting the app's diagram/design.

We discussed the how the MVC components work together and created a diagram to visualise the communication between them and solidify our understanding.
Before splitting up to work individually, we agreed to meet for a catch up at 15:00.

### Afternoon check-in 
We discussed what worked and didn't work and how we were proceeding on solving them.
.
.
.

Remarks: 
* When one of us finished would reach out to the rest of the team to offer help if needed.
* When we encountered issues of non-compliance or error that we couldn't understand we would reach out for the teams advise.
* Brainstorming sessions are energising, help deep understanding and are fun.

## Day 5: 
Friday 22nd September 2023

Pair-work continued to complete the remaining tickets in the sprint. Michaela and Jenny decided to change approach from Bootstrap to html and css after it proved to be too steep a learning curve for the small amount of front-end work required in this project which all team members wanted a chance to try. This lead to a successful page template that can be implemented. Nayan and Ani resolved issues from the previous day to have a functioning user system ready for use. 

We had an end-of-sprint retro to discuss how we had done and had a constructive discussion with lots of useful points of development in future sprints.

## Day 4: 
Thursday 21st September 2023

### Morning standup 

* We started the day by reassigning tasks to ensure that we are working on different tasks from the previous day, promoting a well-rounded development approach.

* Nayan and Ani are focused on getting the sign-up and sign-in pages up and running. We discussed the challenges we faced and agreed to work on resolving these issues throughout the afternoon.

* Michaela and Jenny are working with Bootstrap, and we have successfully incorporated it into the project. We are making sure that Bootstrap integrates seamlessly with the project. Additionally, we discussed deployment on Render and decided to research further on how to effectively use Bootstrap for our tasks.

* We had a discussion about frontend colors and ultimately decided on using a dark mode colour scheme.

### Afternoon check-in 


* Nayan and Ani provided an update on our work with the sign-up page. We also discussed the challenges we encountered and decided to focus on resolving those issues in the afternoon.

* Michaela and Jenny reported that we had successfully incorporated Bootstrap into the project and are now looking into how to use it effectively. We discussed our experiences with deploying on Render and shared our research findings.

## DAY 3:
Wednesday 20th September 2023

### Morning Standup:
In the morning standup meeting, we achieved the following:
* Michaela completed her wiki page regarding the CI/CD spike. After conducting thorough research, she concluded that GitHub Actions is the most suitable choice for us. This is due to its integration with our existing GitHub repository and its user-friendly nature. We discussed the triggering and deployment processes associated with it.
* Nayan shared insights from her investigation into Devise and the sign-up page. She created additional tickets to break down the user sign-up process for more efficient development.
* Jenny provided updates on her AceBook ticket on Render, detailing the necessary configurations to ensure it runs smoothly on Render.
* We collectively reviewed our Trello board and added new tickets related to the CI/CD deployment, user sign up and Render. Furthermore, we reassigned and reviewed existing tickets.

### Afternoon Check-In:
During the afternoon check-in, the following key activities took place:

* Nayan and Jenny completed the Render tickets, ensuring the website's functionality without relying on localhost.
* Michaela and demonstrated GitHub Actions CI process to the team. They tested it with a pull request. Additionally, this demonstration also showcased the utilisation of SimpleCov for code coverage analysis.
* We held our retro session, where we discussed our progress, identified areas for improvement, and set goals, our miro board can be found in the retro section of the Wiki.
* We further refined our ticket breakdown and introduced new ones to ensure a streamlined development process.
* To enhance our project's clarity, we created a workflow diagram outlining the website's entire process. This visual aid will serve as a valuable reference for the team moving forward.


## DAY 2:
Tuesday 19th September 2023

We had already agreed on story points for the tickets so we assigned tickets to each team member. The majority of the tickets we assigned were spikes so we can learn more about the project scope and tools, and outline future tickets. 

We then looked through the code together and looked at the functionality of the server locally to ensure we are on the same page about the existing code. We talked further about how we want to arrange our sprints and check-ins. We agreed on morning stand-ups with afternoon check-ins where completed spike information can be communicated to the whole team and blockers can be noted. We then separated to begin our spikes.

We had an afternoon check-in where we discussed our progress in the spikes which allowed us to note integration points between the areas we are researching. This enabled us to consider how the tools we are researching will interface and gave future direction for our spikes. For example, how the code checking method of using an automated server like Jenkins will integrate with deployment. We came away from this meeting with an understanding of what each member is researching and how each pieces fits together. 

## DAY 1:
Monday 18th September 2023

During our first day we tried to collectively recall the first team project we had completed with our respective teams (i.e Makers B'n'B). 

As a second step we agreed to choose a leader for the day who would be the focal point to coordinate and host the teams on the day activities and also own the forked repository.

We then proceeded, as per Makers setup guidelines on setting up the project. 
We faced many compatibility issues with the Ruby version and 'listen' gem file which held us back for several hours as we were trying to fix the issues together by trying different approaches on our local devices to see what works and what doesn't. 
We had two solution mainly, for two different Ruby versions (the latest Ruby 3.2.1 and Ruby 2.6.10). We decided to first try Ruby 2.6.10, as it was the version closest to the version 'acebook' was based. However, it would still throw errors which would not allow the installation in some of our local devices. Hence, we decided to run it on Ruby 3.2.1 by modifying the 'listen' gem in the 'gemfile'.

Once the project setup was successful, we continued with our Trello-board refinement. 
We broke down the first tickets into more manageable ones and assign them with a complexity number.
We agreed to have a stand-up the next morning, to assign a new leader and continue with the Trello-board tickets assignments and decide regarding our sprints.
