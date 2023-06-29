# 📅 Week 4

> 19-06-2023 - 13-06-2023

During week 4 we had a user test and worked to finish as much of the project as possible.

## 🧍 User test

On monday 19-06-2023 we went to [Eend](https://eend.nl/) in Utrecht. Eend is a digital agency that focuses on accessibility. We went there to user test our prototype and chat about accessibility. We had a great time and got some great feedback.

We made a video of the test we held with Robert-Jan which can be watched [here](https://youtu.be/NeUxsXv6u_k)

Below are some of the most important points of feedback we got:

- The flow to create a new project was understood well.
- Creating a new project took a while to load after submitting the form. We didn't have a loading state, so the user didn't know if the project was being created or if the page was just broken.
- Robert-Jan was a bit speechless when the categories page opened. It was a bit overwhelming.
- When trying to open a "tips & tricks" tab, the button didn't work and it checked the list item instead.
- He felt like there should be roles within the project for designers and developers. There were a bunch of tasks that wouldn't be relevant for designers and vice versa.
- And more.

Generally I'm quite happy we decided to go to Eend for a user test (Thanks for the idea Vasilis!). We got to meet some great people and got some great feedback. I think we can use the feedback to improve the project.

## ⭐ Features

### 🖥️ Dialogs

I worked on the dialogs for the app. I made sure that the dialogs were accessible and that they were styled correctly. I also made sure that the dialogs were responsive and that they worked on mobile. To add and open dialogs on pages I wrote the following code: 

```js
class dialogController {

    constructor () {
        this.messages = {
            'finish_project_incomplete': {
                'title': 'Wait!',
                'slug': 'finish_project_incomplete',
                'image_url':'/images/illustration-wait.svg',
                'image_alt': 'Illustration of a person waiting',
                'message': '<p>Not all items are completed yet, if you continue now the application will not be <span class="text--highlight">100% completed</span>, and will not comply with the legally required guidelines.</p>',
                'button_type': 'link',
                'button': 'I understand',
                'button_href': '/',
            },
            'category_finished': {
                'title': 'Good job!',
                'slug': 'category_finished',
                'image_url':'/images/illustration-celebrate.svg',
                'image_alt': 'Illustration of a person celebrating',
                'message': '<p>This project is now <span class="text--highlight">more completed</span>. <p>Keep it up!</p>',
                'button_type': 'link',
                'button': 'Back to categories',
                'button_href': '?category=returntocategories',
            },
            'level': {
                'title': 'What does level mean?',
                'slug': 'level',
                'image_url': null,
                'image_alt': null,
                'message': '<p>Applications made for the <span class="text--highlight">government</span> are legally required to comply with the WCAG guidelines <span class="text--highlight">level AA</span>.</p><p><span class="text--highlight">WCAG guidelines</span> are guidelines that an application must meet to be accessible to everyone.</p> <p>The checklist is adjusted accordingly, if the checklists are checked off, the application meets this.</p> <a href="https://www.w3.org/WAI/standards-guidelines/wcag/" target="_blank"><i class="icon fa-solid fa-up-right-from-square"></i>More information about WCAG</a>',
                'button_type': 'form',
                'button': 'I understand',
                'button_href': null,
            },
            'assign_users': {
                'title': 'Assign users',
                'slug': 'assign_users',
                'image_url': null,
                'image_alt': null,
                'message': '<p>Select one or multiple users to assign</p>',
                'button_type': 'assign',
                'button': 'Assign users',
                'button_href': null,
            },
            'project_finished': {
                'title': 'Project completed!',
                'slug': 'project_finished',
                'image_url':'/images/illustration-celebrate.svg',
                'image_alt': 'Illustration of a person celebrating',
                'message': '<p>You completed all categories!</p>',
                'button_type': 'link',
                'button': 'Return to dashboard',
                'button_href': '/',
            }
        }
    }

    getMessage(key) {
        return this.messages[key];
    }

}

export default dialogController;
```

The above code is based on a message controller class made by Maijla. I took the base structure of the code and applied the dialogs to it. Using this you can call the class in the router and pass the message you want to show to the dialog component. 

Then, in the index.hbs, the dialogs get rendered based on passed data.

```html
{{#each dialog_messages}}
    {{>dialog this env=../this.env projectUsers=../project.all_users projectId=../this.project.project_id}}
{{/each}}
```

## ❤️ Current prototype

<img src="images-sasja/s4-fin-desktop.gif" alt="Checklist component">