Welcome to my super cool and interesting final reflection! As mentioned several times, I am very proud of my team and the amount of work we were able to achieve within a short period of time. We all worked together really well and established a nice little bond. Our skills and experience all complimented each other, resulting in a nice balance and workload. Each day we held a stand-up to discuss what we have been up to and what needs to be done. These stand-ups also helped us stay realistic when it came to features and enabled us to re-prioritize tasks daily.

I am very grateful to have been able to work with this team on Appclusive. It was a fun project and helped me learn how to not do everything by myself. I knew I could trust the people I worked with and knew they could handle their tasks. I provided as much help as I could to those who needed and shared my knowledge with them. We have used all of our time efficiently, we never slacked and I think it shows. Dare I say... we all deserve at least a 9 for this project? (I know some teachers are allergic to giving 10s)

Like I said, I learned how to let things go. I grew a lot on my soft-skills, rather than the hard technical skills. I took a more project-manager/tech lead roll upon me and focused more on back-end tasks. I was happy to do so and enjoyed my time a lot! Now it's time to reflect upon how I (mostly my team and I since we did this together) applied all the courses of the minor during this Meesterproef.

Have fun reading I guess!

## General

- **Project:** Our application is up and running [on Railway](https://appclusive-production.up.railway.app/landing).
-**Process:** I (tried my best to) tracked my progress each week, documenting what I'd been working on and what not.

## Web app from scratch

- **User Interface - you design, build and test the user interface by applying interface design principles:** Throughout the entire project we continuously worked together on the design of our application to improve where we felt needed. Due to the nature of our project, we felt as though our application should be an example of accesibility, so we tried our best to apply all the rules we were taught at school and WCAG guidelines from our application itself. We also discussed and talked about the UI weekly with Sanne and even had an external party (Eend!) test our prototype. All for the sake of improvement!

- **Code structure - you write modular, consistent and efficient HTML, CSS and JavaScript code by applying structure and best practices. You manage state for the application and the UI:** Early on we started with an Object Oriented approach and worked in components. A lot of our code is split into small pieces, a few of our teammates had received feedback from teachers that it might even be a little too modular. I can see why, but it worked for us! We established coding standards which to our knowledge included the best practices for writing code. I personally think the CSS could've been handled better (I talked about this a lot), but I often felt like it was a 1v5 battle whenever I tried to explain 'my way' of writing CSS, which I knew worked well when it comes to modular css! Right now, I think it is a bit messy. But I also think it is completely understandable, especially since we have never worked together before and all have our different ways of writing code. They still tried their best to stick to the BEM naming conventions that I suggested, so I am grateful and appreciate them for that.

- **Data management - you understand how you can work with an external API using asynchronous code. You can retrieve data, manipulate and dynamically convert it to structured html:** I think if you look at our entire project and it's code, you can tell we are very serious about our data management and know how to retrieve and manipulate our data ;3 

## CSS to The Rescue

- **Experimented with new CSS techniques:** I don't really think any of us really experimented with new CSS techniques, especially considering the fact that our application is called Appclusive for a reason! We provide a checklist for accessibility, so we wanted to make sure our application itself was accessible as well, hence why we tried not to use any new or experimental CSS properties, selectors or techniques.

- **Content, form & interaction come together as one:** 

- **Use CSS and HTML so they compliment each other:** Throughout the project we wanted to make sure our HTML was as semantic as could be, write efficient CSS and use smart selectors such as `:checked`, `+` and `~` to avoid using client-side javascript as much as possible.

- **No frameworks, JS pre-processors, no classes and id's:** As you can imagine, this was not really an option for us. We used classes where we felt it was needed and tried to stick to the BEM naming convention as much as possible.

## Progressive Web App

- **Serverside rendering - you’ve implemented serverside rendering and have articulated how it works and why you should want it:** As mentioned for web app from scratch, I think our entire project and codebase shows we implemented server-side rendering and have a very clear understanding of how to apply it. If we didn't use server-side rendering, I think it would take forever for our application to load.

- **Service Worker - you’ve implemented a usefull Service Worker:** We did not feel like adding a service worker was relevant or needed for our application. We actually felt as if it would potentially hinder the app due to cache. The best strategy would be stale while revalidate, however this means you're always an update behind, which would be kind of be inefficient when working on a checklist with other users.

- **Critical render path - you’ve enhanced the critical render path for a better runtime or percieved performance in multiple ways and have described how you managed to do this:** To be fairly honest, we did not spend much time analyzing our performance or tried to achieve a better runtime or perceived performance. I think overall our application wouldn't score too bad. We already reworked several functions to be more efficient. Most of our logic actually happens in the database itself! Adding a service worker, minifying our js or 
compressing images might have improved our performance. But as mentioned before, this hadn't been our focus. 

## Browser technologies

- **Student can comprehend the core functionality of a use case:** Once we had our first initial meeting with our client Sanne, we created an overview of things to do based on our debriefing. This debrief was then again based upon the project description but also several user stories. Thanks to these user stories we were able to acknowledge what the core functionality of Appclusive was; provide a way for UX-designers to access WCAG-guidelines and explain how to apply them to their design (checklists!).

- **Accessibility - pleasant user experience:** The main reason why our application was created... Make sure UX-designers and others can and know how to create a pleasant user experience for their own digital projects! We tried our best to apply all the WCAG-guidelines ourselves (level AAA!) and tested multiple times to make sure it works the best it can on different browsers and with several ways of navigation (screenreaders, keyboard). We had our prototype and it's flow tested by an external company who themselves focus on accessibility. They provided us with plenty of feedback and insights, which we tried to apply as much as possible.

- **Progressive Enhancement: knows and applied progressive enhancement in their project:** I don't think we specifically focused a lot on progressive enhancement. Early on we determined what our core functionality was and started building from there. We tried to stay away from client-side javascript as much as possible to provide an identical experience for every user. At some point it was inevitable to use javascript, so a progressive enhancement feature would be dialog messages that motivate or give you feedback after you finish a checklist. We were well aware that this would only work for those with javascript enabled, so when we implemented the assign users feature, we knew we were going to use the dialog menu. This also means users who happen to have javascript disabled should not be able to assign tasks. Meaning, via javascript we show the "assign users" button, which you could see as progressive enhancement.

- **Feature Detection - knows how to apply feature detection:** Did not really apply :p As mentioned before, we did not use a lot of experimental or new CSS features. Hence the reason we did not check whether or not certain features work or not.

## Human Centered Design

Not relevant since we did not create/develop this project for a specific user! Human Centered Design primary goal is to make sure you study the situation in which YOUR VERY SPECIFIC USER acts or uses a certain product or how they experience the problem. Based on these insights you can then prioritize their needs and identity and create something that is actually made for them. So, not really relevant for our project. We did however use the same scrum-like approach where we showed our client a prototype each week.

## Realtime Web

I personally did not do anything related to realtime web, but during the final day of the project Laurens added a socket into our app to enable live checklist updates! The way it works is that you basically join a room once you select a WCAG category. Others can then join as well, and as you work on the checklist together, the socket communicates with the server and the client to show when another user has updated a checklist item. Laurens can probably tell you more about it regarding whether or not it all meets the rubrics of the course itself ;3