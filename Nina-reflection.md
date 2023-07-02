I also reflected on my progress per week, you can find that on the corresponding progress pages.

| [Week 1](<nina-week-1>) | [Week 2](<nina-week-2>) | [Week 3](<nina-week-3>) | [Week 4](<nina-week-4>) | [Week 5](<nina-week-5>) |
| --- | --- | --- | --- | --- |

---

These past few weeks have been a lot  of fun. We had a blast and were highly motivated to create an outstanding application. Not only did we enjoy our assigned case, but we also added extra features and even designed our own merchandise. I am incredibly proud of what we have accomplished together in such a short time. Our collaboration was fantastic, with complementary skills and a balanced workload. Daily stand-ups kept us on track and realistic with our goals. Working on Appclusive was a fun experience that taught me the value of teamwork and delegation. I'm grateful for the opportunity to apply the lessons from the minor program. Enjoy reading!

---

## General

- **Project:** You can view our application live on [Railway](https://appclusive-production.up.railway.app/landing).
- **Process:** I tracked and [documented](https://github.com/ChrisvanHvA/Appclusive/wiki/Productbiografie-Nina) my progress from each week. 


## Web App from Scratch

- **User Interface - you design, build and test the user interface by applying interface design principles:** Throughout the entire project, we worked together constantly to improve the design and build of our application where we thought it was needed (or other people thought it was needed). Since our project was focused on making applications accessible, we knew it was only the right thing to do, set an example with Appclusive. We followed the WCAG guidelines (using Appclusive) for our application. We also had weekly discussions with Sanne about the user interface and user experience. We also tested by our prototype with an external party called Eend (an agency that's specialised in accessibility) to see their view on our application.

- **Code structure - you write modular, consistent and efficient HTML, CSS and JavaScript code by applying structure and best practices. You manage state for the application and the UI:** We immediately started working with components and splitting up our code in smaller pieces. It got to a point where Robert told us it might be a little too much for the scope of this project, but we'd already gone with it. I get what Robert is saying but it was actually nice that everything was so split up. 

- **Data management - you understand how you can work with an external API using asynchronous code. You can retrieve data, manipulate and dynamically convert it to structured html:** Instead of using an API, we scraped website to retrieve the desired information. This and all the other ways we retrieve, use and store data in our project shows we took this tasks very seriously.

---

## CSS to the Rescue

- **Experimented with new CSS techniques:** I don't think we really experimented with new CSS techniques, mainly because we wanted our application to be able to be used by everyone (which includes different browser support). We did use some things little things like data attributes and selecting them in CSS by using `^=` which is not really a new CSS technique but takes your CSS to a new level.

- **Content, form & interaction come together as one:** We significantly revamped the initial designs we received. This involved making improvements to various aspects, both major and minor. Our aim was to create a more aesthetically pleasing and comprehensive application. Additionally, we paid attention to smaller yet significant details such as loading states and empty states, which were incorporated to provide a the best user experience possible.

- **Use CSS and HTML so they compliment each other:** During this project we made sure we'd written semantic HTML and efficient CSS. All the key features work with only HTML and CSS and only features that add something extra work with an extra layer of JavaScript. This resulted in our CSS containing a lot of smart selectors such as `^=`, `>`, `+` and `~`.

- **No frameworks, JS pre-processors, no classes and id's:** We threw this one out the door. Especially the no classes en id's part, was something that could never happen. It would result in too much work on the CSS side and changing the structure of something would be an absolute nightmare (to not even start about the fact that we're using the same components on different pages..).

---

## Browser Technologies

- **Student can comprehend the core functionality of a use case:** Before implementing new features, we always assessed their relevance to the project's core. Non-core features were debated for their worth. Because we were a large group, we eventually included many non-core features. Core features were implemented to function without Javascript. After meeting our client, we created a task list based on the project description and user stories.

- **Accessibility - pleasant user experience:** Since our application was about accessibility for applications. We made sure our application was super accessible (and has WCAG level AAA, highest level). Besides having an application that accessible by the rules (WCAG guidelines), we also made sure to test our application and implement feedback from those who'd seen our app.

- **Progressive Enhancement: knows and applied progressive enhancement in their project:** Progressive enhancement was integrated into the project by ensuring that the core functionality operates without JavaScript. Semantic HTML and CSS were primarily utilized, with JavaScript serving only to enhance the application, not to make it work. While the focus was not heavily on progressive enhancement, the "assign users" feature employed JavaScript for displaying the button, which implies progressive enhancement.

- **Feature Detection - knows how to apply feature detection:** Wasn't really applied since we wanted browser support and accessibility for all user. Container queries were actually used, and a fallback was set for this.

---

## Progressive Web Apps

- **Serverside rendering - you’ve implemented serverside rendering and have articulated how it works and why you should want it:** Our whole application is build on serverside rendering, too serve the website to the user as quickly as possible.

- **Service Worker - you’ve implemented a useful Service Worker:** We decided to not implement a service worker, because there were other more relevant things to do. Besides that we knew we were going to get cache issues and that would take a lot of time to fix (we're not really service worker masters).

- **Critical render path - you’ve enhanced the critical render path for a better runtime or perceived performance in multiple ways and have described how you managed to do this:** We did not really focus on the critical rendering path since we were busy with building the key features. We did make sure to add `defer` too our scripts and chose too use svg files since they're smaller then png files.

---

## Human Centered Design


Since our project was not specifically designed for a specific user, the concept of Human Centered Design may not be applicable. Human Centered Design primarily focuses on understanding the behaviors, preferences, and experiences of a specific user in order to prioritize their needs and create tailored solutions. However, we did adopt a similar approach resembling Scrum, where we presented our client with a prototype on a weekly basis.

---

## Realtime Web

We waited with implemented sockets too the last moment, since it wasn't a key feature but more a nice to have. I wasn't directly involved in implementing real-time web functionality, Laurens was the one who incorporated a socket into our application to facilitate live updates for our checklists. This is so when a user checks a WCAG checklist item, and another user is on the same page, they can immediately see the changes.