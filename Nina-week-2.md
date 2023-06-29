For the content of our site, an API would be provided to us. But for some reason we got the link of that API very late, so we decided to take matters into our own hands. We found a [website](https://www.a11yproject.com/checklist/) that has rewritten the WCAG guidelines into a more understandble version and decided to scrape the website.

I'd personally never tried webscraping before but it sounded interesting so I decided to give it a go. I followed the [tutorial: 'Web Scraping with Puppeteer & Node.js'](https://www.youtube.com/watch?v=lgyszZhAZOI), and quickly realised that it wasn't as difficult as I thought it would be. The tutorial gave me enough information to get started, and I was able to start playing around. 

When trying to scrape, I quickly stumbled upon items that aren't immediately shown (which means they're not in the DOM, and you can't scrape them) on the website, but are shown when you click on the item. To fix this you can tell your webscraper to first click the item, and then scrape the information.

I scraped the necessary information and added it to a JSON file, so it could be used in the project. I quickly realised that the website (so now also the JSON file) missed an important piece of information. The website didn't contain the level of WCAG, which is important to know when you're trying to make your website accessible. The website did contain a link to the official WCAG guidelines, so I decided to scrape all of those pages as well. I took the title and level from every single item and added it to the JSON file. I compared the titles from the original JSON file and the new JSON file, and matched the correct level to the titles.

```js
// scraping the rewritten WCAG guidelines
import puppeteer from 'puppeteer';
import { promises as fs } from 'fs';

async function start() {
	const browser = await puppeteer.launch({ headless: 'new' });
	const page = await browser.newPage();
	await page.goto('https://www.a11yproject.com/checklist/');

	const data = await page.evaluate(() => {
		const categories = Array.from(document.querySelectorAll('[data-checklist-category]'));

		let wcagCategoryId = 1;
		let wcagItemId = 1;

		const extractItemData = async (item, wcagId, wcagCategoryId) => {
			const description = item.querySelector('.c-checklist__title').innerHTML;

			const detailButton = item.querySelector('.c-checklist__summary');
			await detailButton.click();

			const wcagLink = item.querySelector('.c-checklist__link');
			const title = wcagLink ? wcagLink.textContent.replace(/^\d+\.\d+\.\d+\s*/, '') : null;
			const tip_description = wcagLink ? item.querySelector('.c-checklist__description').innerHTML : null;
			const ref_link = wcagLink ? wcagLink.href : null;

			return {
				wcag_item_id: wcagItemId++,
				title: title,
				description: description,
				wcag_level: '',
				ref_link: ref_link,
				tip_description: tip_description,
				parent_id: wcagCategoryId
			};
		};

		const extractCategoryData = async (category) => {
			const title = category.querySelector('.c-heading-large').textContent;
			const descriptionElement = category.querySelector('.c-preface');
			const description = descriptionElement ? descriptionElement.textContent : null;

			const checklistItems = Array.from(category.querySelectorAll('.c-checklist'));

			const items = await Promise.all(
				checklistItems.map((item) => extractItemData(item, wcagCategoryId, wcagCategoryId))
			);

			return {
				wcag_id: wcagCategoryId++,
				title: title,
				description: description,
				items: items
			};
		};

		return Promise.all(categories.map(extractCategoryData));
	});

	let wcagItemId = 1;
	let wcagCategoryId = 1;

	data.forEach((category) => {
		category.wcag_id = wcagCategoryId++;

		category.items.forEach((item) => {
			item.wcag_item_id = wcagItemId++;
			item.parent_id = category.wcag_id;
		});
	});

	const dataJSON = JSON.stringify(data, null, 2);
	await fs.writeFile('wcag.json', dataJSON);

	await browser.close();
}
start();
```

```js
// scraping the levels from the WCAG guidelines based on the previously scraped links
import puppeteer from 'puppeteer';
import fs from 'fs';

function readWCAGFile() {
	return new Promise((resolve, reject) => {
		fs.readFile('wcag.json', 'utf8', (err, data) => {
			if (err) {
				reject(err);
				return;
			}

			const jsonData = JSON.parse(data);

			const wcagHrefs = [];

			for (const element of jsonData) {
				if (element.items) {
					for (const item of element.items) {
						if (item.ref_link) {
							wcagHrefs.push(item.ref_link);
						}
					}
				}
			}

			resolve(wcagHrefs);
		});
	});
}

readWCAGFile()
	.then((wcagHrefs) => {
		async function scrapeTextFromUrl(url) {
			const browser = await puppeteer.launch({ headless: 'new' });
			const page = await browser.newPage();
			await page.goto(url);

			const scrapedData = await page.evaluate(() => {
				let elements = Array.from(document.querySelectorAll('.sctxt'));
				if (elements.length === 0) {
					const h1Element = document.querySelector('#main h1');
					if (h1Element) {
						const textContent = h1Element.textContent.trim();
						const colonIndex = textContent.indexOf(':');
						const titleWithLevel = textContent.substring(colonIndex + 1).trim();
						const title = titleWithLevel.split('(')[0].trim();
						const level = titleWithLevel
							.match(/\(Level [A-Z]+\)/)[0]
							.replace(/[()]/g, '')
							.replace('Level ', '');
						return [{ title, level }];
					}
					return [];
				}

				return elements.map((element) => {
					const title = element.textContent
						.split(':')[0]
						.trim()
						.replace(/^\d+\.\d+\.\d+ /, '');
					const level = element.textContent
						.match(/\(Level [A-Z]+\)/)[0]
						.replace(/[()]/g, '')
						.replace('Level ', '');
					return { title, level };
				});
			});

			await browser.close();
			return scrapedData;
		}

		async function scrapeTextFromUrls(wcagHrefs) {
			const scrapedDataList = [];

			for (const url of wcagHrefs) {
				const scrapedData = await scrapeTextFromUrl(url);
				scrapedDataList.push(scrapedData);
			}
			return scrapedDataList;
		}

		scrapeTextFromUrls(wcagHrefs)
			.then((scrapedDataList) => {
				const jsonContent = JSON.stringify(scrapedDataList);
				fs.writeFile('levels.json', jsonContent, 'utf8', (err) => {
					if (err) {
						console.error('Error writing to file:', err);
					}
				});
			})
			.catch((error) => {
				console.error('Error:', error);
			});
	})
	.catch((error) => {
		console.error(error);
	});
```

```js
// matching the scraped levels with the scraped WCAG items
import fs from 'fs';

const dataFile = fs.readFileSync('wcag.json');
const levelFile = fs.readFileSync('levels.json');

const data = JSON.parse(dataFile);
const levels = JSON.parse(levelFile);

const titleToLevelMap = {};
levels.forEach((item) => {
	if (item.length > 0) {
		const { title, level } = item[0];
		titleToLevelMap[title] = level;
	}
});

data.forEach((section) => {
	section.items.forEach((item) => {
		const { title } = item;
		const level = titleToLevelMap[title];
		item.wcag_level = level || 'A';
	});
});

const updatedData = JSON.stringify(data, null, 2);

fs.writeFileSync('data.json', updatedData);
```

---

This week, I also set up Passport.js for authentication. Initially, I began by working with a static JSON file to handle user data. When the connection with the database was implemented into our project, I updated the code to integrate our database for a more dynamic and scalable solution. See the full Passport.js configuration file [here]().

During the process, I implemented Passport's serialization and deserialization methods to manage user sessions. I also created two authentication strategies: 'local-signup' for user registration and 'local-login' for user login. These strategies utilize the LocalStrategy from Passport.js and handle the validation and authentication processes.

I implemented bcrypt, a powerful library for secure password hashing. Password security is of utmost importance, and bcrypt provides a reliable and industry-standard solution to protect user passwords. In our code, I utilized bcrypt to securely hash user passwords before storing them in our database. By incorporating bcrypt's hashing algorithm, we can effectively protect sensitive user information.

```js
const generateHash = async (password) => {
    const saltRounds = 10;
    const hash = await bcrypt.hash(password, saltRounds);
    return hash;
};

const validPassword = async (password, hashedPassword) => {
    return await bcrypt.compare(password, hashedPassword);
};
```

I implemented the Connect-Flash middleware into our project to enhance the user experience by providing informative flash messages. Connect-Flash is a popular middleware that allows us to temporarily store and display messages across requests. I incorporated flash messages into the Passport.js authentication strategies, ensuring that the appropriate flash messages were displayed based on the outcome of the authentication process. This immediate feedback greatly improves the user experience by providing clear and concise messages that guide users through the registration and login processes.

```js
if (password !== confirmPassword) {
    return done(
        null,
        false,
        req.flash('registerMsg', 'Passwords do not match..')
    );
}
```
Overall, setting up Passport.js and integrating it into our project was a significant accomplishment this week. This implementation provides a reliable authentication solution and enhances the security of our application.

---

To make the authentication flow complete, I also added the ability to update your password and the possibility to set a new password if you've forgotten your old one. 

For the possibility to set a new password, I used `jsonwebtoken` (to create a link (available for 15min.)) for the user so that they can set a new password) and `nodemailer` (to actually send an email with the link to the user).

```js
import dotenv from 'dotenv';
dotenv.config();

import express from 'express';
import UserModel from '../models/userModel.js';
import jwt from 'jsonwebtoken';
import nodemailer from 'nodemailer';

const router = express.Router();
const userModel = new UserModel();

const JWT_SECRET = process.env.JWT_SECRET;

const transporter = nodemailer.createTransport({
    service: process.env.MAILER_SERVICE,
    auth: {
        user: process.env.MAILER_MAIL,
        pass: process.env.MAILER_PASS,
    },
});

router.get('/', (req, res, next) => {
    res.render('forgotPassword', { noNav: true });
});

router.post('/', async (req, res, next) => {
    const { email } = req.body;

    try {
        const user = await userModel.getUserByEmail(email);

        if (!user) {
            res.render('forgotPassword', {
                noNav: true,
                message: 'User not found',
            });
            return;
        }

        const secret = JWT_SECRET + user.password;
        const payload = {
            email: user.email_address,
            id: user.user_id,
        };
        const token = jwt.sign(payload, secret, { expiresIn: '15m' });
        const link = `http://localhost:5500/reset-password/${user.user_id}/${token}`;

        const mailOptions = {
            from: process.env.MAILER_MAIL,
            to: user.email_address,
            subject: 'Appclusive: password reset',
            text: `Click the link (expires in 15m) to reset your password: ${link}`,
        };

        transporter.sendMail(mailOptions, (error, info) => {
            if (error) {
                console.log(error);
                res.render('forgotPassword', {
                    noNav: true,
                    message: 'Error sending password reset email',
                });
            } else {
                console.log('Email sent:', info.response);
                res.render('forgotPassword', {
                    noNav: true,
                    message: 'Password reset link has been sent to your email',
                });
            }
        });
    } catch (error) {
        console.log(error);
    }
});

export default router;
```

---

## Reflection

This week has been quite eventful as I made notable progress on our project. One of the main tasks was to obtain the necessary content for our website, which was supposed to be provided through an API. Unfortunately, we received the API link very late and weren't exactly happy with its contents, so we decided to take matters into our own hands. In addition to web scraping, I also worked on implementing authentication using Passport.js. Something I'd done once before in a different project, but didn't really know a lot about.  

Overall, this week was quite productive. I managed to overcome the challenge of obtaining content without the API by implementing web scraping techniques. Additionally, I made significant progress in implementing authentication using Passport.js, ensuring the security of our application. These accomplishments contribute to the overall success of our project and bring us closer to our goals.