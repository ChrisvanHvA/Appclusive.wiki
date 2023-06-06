- [Week 1](#week-1)
- [Week 2](#week-2)

## Week 1

> 30-05-2023 - 02-02-2023

The first week of the Appclusive Meesterproef project was all about setting up the project and our workflow. After our initial meeting with Sanne (client), we decided that rather than work in two groups of three, we would work in one big group of six. We decided to work in one bigger group so rather than we create two very similar prototypes, we could deliver one completely functional product. Since this is a project with a team of six people, we spent the first few days setting up our repo, discussing coding standards and choosing our worktools.

After our initial setup was completed, I went work on the "project card component". This card shows the overall status of a project and will often be displayed in a list with other project cards. Because this card may be used in other places on the website, we decided it should be a Handlebars component, rather than be hardcoded on a singular page. All data on the card is dynamically generated from some dummy data. The appearance of the card may change at a later stage of the project because part of the team is working on a complete redesign of the site. Below is a picture of what the component currently looks like.

<p align="center">
	<img src="images-laurens/s1-project-card.png" alt="project card">
</p>

## Week 2

> 05-06-2023 - 09-06-2023

In week 2, I started working on the mobile version of the navigation. The mobile nav is a header with some more colorful / playful styling. This is done to simulate a more "appy" look and feel. The mobile and desktop version of the nav are two seperate HTML containers built into a singular handlebars component. This is done so any page that has the desktop navigation, also has the mobile navigation. Both navigations are conditionally shown using css `max-width` breakpoints. Below is a picture of what the mobile navigation currently looks like. Note that the colors are not final and will change in the future.

<p align="center">
	<!-- todo: normaal plaatje zonder pis -->
	<img src="images-laurens/s2-mobile-nav.png" alt="mobile navigation header">
</p>
