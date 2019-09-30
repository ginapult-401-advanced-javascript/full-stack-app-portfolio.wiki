Create a portfolio content management system that allows users to create their own portfolios. The application will give users access to create, delete and/or update their data. 

# MVP
## Back End
* it will include at least 2 models/mongoose schemas with full CRUD
* it will be implemented with traditional Express RESTFUL API

## Front End
* State management will be implemented using Redux
* Components will be implemented using state
* Front end will allow full CRUD on the models created in the back-end

## Full-Stack
* the system will support User Authentication/Authorization
* users will be able to log in/log out and get access to the models they own

## Initial Sketch
![Full-Stack Project Proposal Sketch](https://github.com/ginapult-401-advanced-javascript/full-stack-app-portfolio/blob/master/assets/project-proposal.jpg)

# Stretch goals:
* styling/animation
* 3 project cards working

# Instructor feedback:
This looks great. Here are my specific milestones to focus on:

1. At least one model should be a "User" model and you can decide how many other models you need for your portfolio data.
2. There should be a View for Auth - this could be hidden if portfolio data is present but should be present somewhere in the App.
3. Portfolio data needs to be displayed in a sensible way - this will be left up mostly to your interpretation, but if data exists in the database, it should be displayed in a portfolio style view.