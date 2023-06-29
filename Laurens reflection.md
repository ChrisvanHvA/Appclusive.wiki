doe ik lekker niet blehhhhhh

## General

These points are in each rubric, so I'll just list them here:

- **Project:** Our application is up and running [on Railway](https://appclusive-production.up.railway.app/landing).

-**Process:** I tracked my progress each week, documenting what I'd been working on and what my plans for the coming week were. For once, I actually did this throughout the project rather than doing everything last minute😱.

- **User experience:** This point of the rubric is implemented by thoroughly checking and improving the user experience and accessibility of the application. This isn't something we did at the end, but something we did all throughout the project. We made sure that the application was accessible for everyone, and that the user experience was as good as possible. We did this by testing the application with our target audience, and by using the feedback we got from them to improve the application.

## Web app from scratch

- **Code structure:** This point is applied by writing modular code, to the point where Robert even said "it may be too modular for the scope of this project". He said this wasn't a bad way of working but that it was a bit overkill for this project. Of course, we also applied best practices for writing code. We even [documented these practices in our wiki](Coding-standards).

- **Data management:** We implemented this point in our project by basically building our own API with webscraped data. This data and all other data we store in our database is used as efficiently as possibe. I don't know what could be more "data management" than this😎.

## CSS to the rescue

- **Experimented with new CSS techniques:** This point was hard to apply to this project, since experimental CSS techniques often aren't widely supported, which is kind of important for this project. As such, I avoided the `:has` selector and others like it as much as possible. The places where I did apply the `:has` selector are places where it's purely to make something look a little nicer, without breaking the page if it's not supported.

- **Content, form & interaction come together as one:** This point is applied by giving the initial designs we were given a big overhaul, to make the application "feel nicer" and more complete. Also, smaller but important details like loading states, empty states etc. were added to the application to make it feel more complete.

- **Use CSS and HTML so they compliment each other:** This project, I changed quite a lot of code to use pure CSS and HTML. For example, the team had built some toggles which opened a hamburger menu or switched a view from horizontal list to vertical. This was done with Javascript and CSS classes. I reworked these features to use pure HTML and CSS using checkboxes and the `:checked` selector in combination with sibling selectors `+` & `~`. This made these components functional without any Javascript

- **No frameworks, JS pre-processors, no classes and id's:** I'm not even gonna lie, we kinda threw this one out the window because it felt very specific to the CSS to rescue's case and it wouldn't make sense to apply it to this project. I personally prefer to use very little classes and mostly use element targeted CSS, however for this project we decided to use [CSS BEM](https://getbem.com/introduction/) so we used a lot of classes.

## Progressive web apps

I couldn't find a rubric for this subject

## Browser technologies

- **Understanding core functionality:** Before starting work on any new features, we always discussed it's importance to the core of the project. If it wasn't important to the core of the project, we'd debate whether it was worth the time to implement it. Since we were working in quite a big group, we did add a lot of "non-core" features. If a feature was important to the core of the project, we'd make sure to implement it in a way that it would work without Javascript.

- **Progressive enhancement:** Progressive enhancement is applied throughout this project by making sure that the core of the application works without Javascript. This is mostly done by using semantic HTML and CSS where needed. Javascript is only used to enhance the application, not to make it work.

- **Feature detection:** Though the `@supports` rule isn't applied anywhere within our project. I personally made sure to set fallback values when using values that aren't supported globally. For example, when using container query units, I also set a fallback value for browsers that don't support them.

## Human centered design

**User needs:** Though this point in the rubric is about thinking of the needs of one specific person, I still decided to include it here. We made sure to think of the needs of our target audience, and to make sure that the application was accessible for as many people as possible.

- **Testing:** We tested our project in week 4 at Eend, which is a design agency in Utrecht. With the feedback we got from them, we improved our prototype a lot. We also tested each other's functionalities throughout the project, to make sure that everything worked as expected.

<!-- todo -->
- **Test results:** 

## Realtime web

- **Client- server interaction:** In our project, the client and server interact with each other on basically every page. For example, creating a project, joining a project, etc. all require the client to send data to the server, and the server to send data back to the client.

- **Data management:** This point is mostly applied within the checklist page, where checklists get updated across all clients in realtime. This piece of code requires the server to keep track of all clients that are connected to a project category, and relay that data to the client.

- **Multi- user suppport:** As many users as are in a project can connect to the same project category, and see each others changes in realtime. There is no limit to how many users can be in a project (except if you somehow have an array with over 500mb of user id's 😉 https://supabase.com/pricing). 