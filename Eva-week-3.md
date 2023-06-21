# Week 3

> 12-06-2023 - 16-06-2023

We started off this week by discussing some feedback we got from Sanne on our Figma design and distributing some new tasks (issues). We explained to her last Friday that we weren’t sure about the sidebar in her design and would prefer to add an alternative for this in the design because it didn’t match at all with the design we made for mobile. She said we could try and match the sidebar a little bit more with the mobile design. I first looked up some examples for inspiration on dribble and then tried to match it with our current content for the sidebar while keeping in mind the style of the mobile design. I made multiple versions of the same sidebar, discussed this with the group for some feedback, and we decided which was the best one. After that I put the design on the feedback board for Sanne to review later that week.

<p align="center">
	<img src="images-eva/infofigmasidebar.png" alt="figma design for information sidebar">
</p>

On Monday, we had a meeting with Vasilis and discussed our progress and some of the struggles we had. We also proposed the idea of some user testing we would like to do with some peers and maybe Eric. Vasilis suggested we try some mailing design agency’s if they wanted to test our app. After the meeting, we set up and sent out some e-mails.

I also had a code review with Robert this week. I didn't have any questions, but Robert gave some feedback on semantics and the structure of our project. Sasja was also there, and we together got some general feedback about the structure of the project. Since it is a very large project, we have a very complex file structure with a lot of files and nested folders. But we assured Robert with the fact that we have some strict coding standards and structure, which makes it easier for us to work together and code in other people's code. We use BAM for example and nesting for CSS and put pieces of code and SVG’s in partials. We also use the same units (rem) and ‘clamp’ for CSS styling and use only arrow functions, var and let for JavaScript. Furthermore, we have consistent branch names, only merge branches together and use prettier to keep thing neat.

Next up, the information sidebar for mobile and desktop wasn’t done (made) yet, so I picked up that task. The design was already in Figma, so I coded it in HTML and CSS and made sure the styling was similar to the Figma design. The sidebar is only visible on mobile when the user presses the info button for more information about the project. So I had to add a little bit of JavaScript, furthermore I made sure it looked good on desktop and made it responsive. After that, I had some thoughts about the position of the info button on mobile, so I asked the group for some feedback on it and made sure it was sticky.

<p align="center">
	<img src="images-eva/infosidebarmobile.png" alt="figma design for information sidebar">
	<img src="images-eva/infosidebar.png" alt="figma design for information sidebar">
</p>

On Friday, we had a meeting with Sanne and showed her a demo of the app so far. She liked seeing the app already working and gave us some feedback. She also told us she will give some feedback on the Figma design on Monday.