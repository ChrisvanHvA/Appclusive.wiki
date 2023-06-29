> 05-06-2023 - 09-06-2023

In week 2, I started working on the mobile version of the navigation. The mobile nav is a header with some more colorful / playful styling. This is done to simulate a more "appy" look and feel. The mobile and desktop version of the nav are two seperate HTML containers built into a singular handlebars component. This is done so any page that has the desktop navigation, also has the mobile navigation. Both navigations are conditionally shown using css `max-width` breakpoints. Below is a picture of what the mobile navigation currently looks like. Note that the colors are not final and will change in the future.

<p align="center">
	<img src="images-laurens/s2-mobile-nav.png" alt="mobile navigation header">
	Note: some changes were made to the mobile nav by others
</p>

After this, I realized our pages were coming together nicely, but lacked some interaction. To add more interactivity to our pages, I wrote a middleware script which manages which javascript file gets loaded per page. So rather than having all javascript loaded on all pages, smaller modules can be loaded as needed on a per page basis. Below is some of this code.

```js
const setHeadData = async (req, res, next) => {
	const path = req.originalUrl.split('?')[0];
	res.locals.head = data[path] ?? data.fallback;
	next();
};

const data = {
	'/new-project': {
		title: 'New Project | Appclusive',
		description: 'Create a new project',
		scripts: ['createProject']
	},
	fallback: {
		title: 'Appclusive',
		description: '',
		scripts: []
	}
};
```

The above code is the middleware that gets called on every route which supplies the names of the correct javascript files. This middleware is also used for setting the document title and description. In the future this code could also be used to provide more metadata for each page. Below is shown how this data is used in the handlebars layout.

```hbs
<title>{{head.title}}</title>
{{#each head.scripts}}
	<script src='/js/{{this}}.js' type='module'></script>
{{/each}}
```

### Code review

In week 2, I also had a short code review with Joost. Since this was only week 2 of the project, we mostly looked at the overall structure of the code and the coding standards we set for ourselves. Joost was happy with the structure of the code and the coding standards. He also gave us access to his api with data about the WCAG guidelines. However, we chose to keep our current data source of webscraped data from [a11yproject](https://www.a11yproject.com/checklist/). This website provides the WCAG guidelines in a readable format and also provides tips on how to implement these guidelines. We chose to use this data source because it is more readable and provides more information than the api from Joost.

## [Week 3](<Laurens week 3>)
