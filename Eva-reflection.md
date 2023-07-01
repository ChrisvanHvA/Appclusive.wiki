# Reflection

So at last the reflection of the "meesterproef". First of all I would like to say that I've really enjoyed these past few weeks working with a great team, we had so much fun and were all super motivated and eager to build a great application. We all liked our case so much, we eventually ended up adding even more features of our own. We also created our own design and even made some merch! I think it is right to say that I am super proud of what we build. 

As a team, we quickly made some coding standards which made it easier to code together and to merch branches eventually. Each day we had a standup of what the progress of the application was, what needed to be done en what we're struggling with. We created all tasks in GitHub project, this made it so much easier for us to work all together and more efficient.

The project in general really helped me to get an understanding of what it's like to code all together in a team. I haven't done such projects before with merging branches and coding standards, but I learned a lot from my team members. I did sometimes found it difficult to say I really liked a certain task and would love to pick it up. But eventually all tasks were distributed evenly.

## General

- **Project:** Our application is up and running [on Railway](https://appclusive-production.up.railway.app/landing).
-**Process:** I documented what our progress as a team but also my individual progress each week in the wiki. 

## Web app from scratch

- **Code structure - you write modular, consistent and efficient HTML, CSS and JavaScript code by applying structure and best practices. You manage state for the application and the UI:** In week one, we created a file with coding standards which mad it easier for us to code all together and added structure and consistency. For HTML, we used handlebars to create partials and to insert data. We made partials for SVG's headers and the sidebar. This made it all a lot easier. For CSS, we used BEM, this was personally new for me. I had some struggles at the beginning with it to figure out how to use class names mainly, but eventually it got easier, and I saw the value of it. For JavaScript, we discussed that we would only use ES6. This means arrow-functions,  const and let and declaring variables above the function.

- **User Interface - you design, build and test the user interface by applying interface design principles:** We tested our application every week with our client Sanne. She would give us feedback during the meetings and also later on in the Figma design. We would discuss this feedback after every meeting in order to make iterations on the project. We set up some tasks after each meeting, so we knew what Sanne wanted. But we also implemented a lot of our own into the design, where we thought it was needed. I for example redesigned and build Sanne's sidebar because it wasn't handy at all, it took up a lot of space, wasn't scalable for mobile en most of the buttons in the sidebar weren’t necessary.

- **Data management - you understand how you can work with an external API using asynchronous code. You can retrieve data, manipulate and dynamically convert it to structured html:** I understand clearly how the data flow of our project works and how it is retrieved and implemented trough handle bars into our application.

## CSS to The Rescue

- **Experimented with new CSS techniques:** I have experimented with some new CSS techniques. One of them was the :has selector, this one did come in handy a lot with the styling of pages. I also learned for my teammates how to use clamp for the sizing of elements! This was new to me, but very easy and handy to work with.

- **Content, form & interaction come together as one:** The styling of the elements suits the elements itself. In other words, it behaves as it should behave, and it looks like what it should look like. The checklist in our application looks like a checklist with checkboxes that you can check, as it is checked the styling changes and the checklist item turns blue with a blue checkmark. There are also hover states I designed for links because a link should act as a link and for the cards I've done the same thing, a card should be able to flip, so we did just that.

- **Use CSS and HTML so they compliment each other:** We made sure the right HTML elements were used for the right content or function. This made it easier for us to use pseudo-selectors and states with the styling of the elements in CSS. We also used nesting in the CSS so that it was easier for us to read. This also made it easier to trace back to the HTML. We all wrote this down in our coding standards file in the wiki.

- **No frameworks, JS pre-processors, no classes and id's:** Since our project was so big, it was impossible for us to not use classes for the styling of HTML elements. There were so many partials and pages that the specificity of selectors just wasn't enough.

## Progressive Web App

- **Serverside rendering - you’ve implemented serverside rendering and have articulated how it works and why you should want it:** Every page I created in handlebars is rendered server side together with the right data. Although I didn’t do much server side, we still had some discussing during our standups, so I understood how it worked. We also implemented a separate router folder in order to make the files less messy and to add file structure. Without it, we the application wouldn't have been dynamic at all, and we wouldn't be able to connect a database unless it was an API.

- **Service Worker - you’ve implemented a usefull Service Worker:** We did not implement a service worker since it wouldn't be useful to for our application. Appclusive is an application that needs to be able to be connected to a database at all times, therefore the service worker wouldn't be of any use.

- **Critical render path - you’ve enhanced the critical render path for a better runtime or percieved performance in multiple ways and have described how you managed to do this:** We didn't spend a lot of time optimizing the application for a better runtime. This was because the main focus of our application was on the user stories and on making all our features work all together. We did try of course to make our application as fast as possible by keeping our code as clean and short as possible. It is a possibility however to minimize some of our code in the future.

## Browser technologies

- **Student can comprehend the core functionality of a use case:** After we got our user case, we immediately made some question to ask Sanne about the case. This made it easier for us to understand the user case, and we could hear Sanne perception of the case. After, we wrote our own debriefing and setup some tasks based on the user stories that were given to us. We used the user stories as the building blocks for our application. These were the must-have features of our application.

- **Accessibility - pleasant user experience:** This actually was our case... This is what Appclusive was created for in the first place, to provide a better user experience for checking the WCAG-guidelines. You see, the problem with the WCAG-guidelines is that it's written in such a complex way it is not easily understood by many designers and developer. Besides this, it's just one very very very long list of rules/laws. No fun to go through, as one might say. We made sure this experience is far better. By using WCAG-guidelines in "human language" and creating easy checklists to complete. We ordered everything into categories and made it possible to work on the WCAG-guidelines on multiple projects at the same time.

- **Progressive Enhancement: knows and applied progressive enhancement in their project:** We didn't specifically focus on progressive enhancement, but we did keep it in the back of our minds. Eventually we had to give into the urge to do so, and we therefore made sure that certain elements were available and accessible without having to use JavaScript. For example, the sidebar opens without having to use JavaScript, but by simply tabbing through the navigation of the element. We also made sure the sidebar on the checklist page was accessible without JavaScript. But for some elements, this also wasn't the case. Some things in our application simply don't work without JavaScript because it was inevitable.

- **Feature Detection - knows how to apply feature detection:** We simply choose what features will work on most browsers, which wouldn’t work at all. The ones that wouldn't work on at least 89% of the browsers we just didn't use. It was too risky to implement them.

## Human Centered Design

-**Design Principles - Student shows how the Exclusive Design Principles are applied in the design. The principles study situation, prioritize identity, ignore conventions and add nonsense are well explained. Based on the principles, it is made clear how they have contributed to improving the design.** Of course, the exclusive design principles belong in Appclusive. We studied our user stories and tested in order to study the situation. We prioritized identity by using Sanne's designs and wishes, we ignored conventions by eventually designing our own mobile versions of Sanne's design and added nonsense by adding funny animations and creating our own Appclusive dog.

-**Testing - There was testing every week and everything is thoroughly documented and recorded. Conclusion were drawn based on the testing.** We tested our application two times, once at Eend and once with Sanne on the TTH. We met a plan for testing in advance and discussed what we wanted to get out of the testing. Furthermore, we filmed everything while we were testing at Eend, so we can go through the video later and write down conclusions. We discussed everything we're testing, so we can make iterations on our design.  

## Realtime Web

-**Multi-user support Multiple clients can connect to the server. Interaction works as expected and is not dependent on the number of clients. You can explain how your app approaches this.** We didn't work with sockets at first because we didn't it was necessary in order to make our application work. We did decide that it can come in handy in the future, so we don't have to refresh the app to see what other people have checked on the checklist. Eventually, we decided to implemented it in order to make users work together on the same checklist, this way the user doesn't have to refresh the checklist every time to see what has already been done. I didn't implement this feature into our application, but it was something I came up with.

-**Client-server interaction By interacting with the app, a user can influence the data model of the server in real time by directly modifying data OR by influencing API requests between server and source. The student has set up the data manipulations.** Users are able to add data to the database by creating an account. They are also able to log in with this account they have created. For this, I've created a login page. User are also able to influence the data of their account when they're logged in, they can set a theme for the application or edit their username.

-**Data management The server maintains a data model and each client is continuously updated with the correct data.**
We did work with data in our project and have connected a database and an API, but I personally didn't work much with the database, therefore I didn't create any data models. But clients in our application are continuously updated with the correct data, they can do so by editing their account or joining a project.