# 📅 Week 5

> 26-06-2023 - 30-06-2023


Week 5 was the last week of the project. In this week we worked hard on getting the final prototype ready for the final presentation and expo.

My team went full speed ahead to fix all issues and add new fun features. We added features such as search, project notes, live checklist edits using sockets, and validators.

During this week I worked on several fixes and features: 

## ⭐ Features

### 👀 States

I made sure that the app is well provided with several states. This includes loading states, error states (such as a 404) page and empty states. 

<img src="images-sasja/loading.png" alt="Checklist component">

The loading state is displayed when the app is loading data. This generally happens when a user submits a form. The loading state is displayed until the data has been loaded.

<img src="images-sasja/4040.png" alt="Checklist component">
404 state dog created by Chris

The 404 state is displayed when a user tries to access a page that doesn't exist. This can happen when a user enters an invalid url or when a user tries to access a page that has been deleted.

<img src="images-sasja/empty-state.png" alt="Checklist component">

The empty state is displayed when a user tries to access a page that doesn't have any data yet.

### ✅ Progression

To give the user a better experience of the app, I added a separate state whenever the a progressbar is 100% filled. On the categories and checklist page, the progressbar is updated live and has a smooth transition. whenever the bar reaches 100% it turns green, has a small animation and the a dialog appears congratulating the user.

<img src="images-sasja/progress-bar.gif" alt="Checklist component">

On other pages, such as the dashboard, progress bars will appear green when completed but will not have the animation. Neither will a dialog appear.

### 🖥️ Assign user dialog and styling

A feature we were missing from the app, but that was requested by the client, was the ability to assign users to a checklist. This way a user can see which checklists they have to complete.

For this feature I helped add the styling and dialog.

<img src="images-sasja/assign-users.gif" alt="Checklist component">

<br>

The following piece of code is used to show the users in the checklist item: 

```html
    <span class="checklist__users">
        {{#if isAdmin}}
            <button aria-label="Assign users" class="btn--user hide" type="button">
                <i class="icon fa-solid fa-user-plus"></i>
            </button>
        {{/if}}

        {{#if (gt assignees.length 2)}}
            {{#each assignees}}
                {{#if (lt @index 2)}}
                    {{>profilePicture imgUrl=this.profile_pic fullName=this.full_name}}
                {{/if}}
            {{/each}}
            <span class="profile-pic user__counter">+{{subtract assignees.length 2}}</span>
        {{else}}
            {{#each assignees}}
                {{>profilePicture imgUrl=this.profile_pic fullName=this.full_name}}
            {{/each}}
        {{/if}}
    </span>
```

### 🔍 HTML Validator

One of the biggest features I worked on this week was the HTML Validator. I chose to build this validator because of the following user story:

> As a UX designer, I want to be able to find all information about digital accessibility in one place, so that I don't waste time searching for the right information.

While we did have the entire wcag checklist available, there wasn't much else about accessibility in the app. I find HTML validation to be a very important part of accessibility, so I decided to build a validator for it.

While doing research about this topic I came across the [W3C Markup Validation Service](https://validator.w3.org/). This is a free service that allows you to validate your HTML code. Turns out the also have an [API](https://validator.w3.org/docs/api.html#:~:text=For%20programmatic%20checking%20of%20modern%20HTML%20documents%2C%20use,the%20following%20documentation%3A%20W3C%20HTML%20Checker%20GET%20interface) that you can use.

I first created a small demo to propose to my team. While building the demo I found out how easy to use this API actually is. After getting the go-ahead from my team I started building the validator.

The required HTML for this tool is quite simple: 

```html
<div class="validator__header">
    {{>pageTitleHeader title="Validator"}}

    <p>Validate your HTML so it's ready for the web</p>
</div>

<div class="validator__error hide">
    <i class="icon icon--error fa-solid fa-circle-exclamation"></i>
    <p></p>
</div>

<form class="validator__form" action="/validator/result" method="POST">
    <textarea 
        class="textinput validator__text" 
        id="html" 
        name="html" 
        placeholder="Paste your HTML here" 
        maxlength="10000">{{#if html}}{{html}}{{/if}}</textarea>
    <small class="description-char-counter"></small>
    <button class="btn" type="submit">Validate HTML</button>
</form>
```

I needed a simple form with a textarea in which the user could paste their HTML. Then, on submit, the form would send a POST request to the server, which in turn would send a GET request to the W3C API using the content from the from. The API would then return a JSON object with the results.

```js
router.get('/', async (req, res) => {
    res.render('validatorTool', {
        ...res.locals,
        title: 'Validator',
        loading: true
    });
});

router.post('/result', async (req, res) => {
    const data = req.body.html

    const validatedHTML = await validateHTML(data)
    
    res.render('validatorTool', {
        ...res.locals,
        title: 'Validator',
        validatorMessages: validatedHTML,
        html: data,
        loading: true
    })
})

async function validateHTML(html) {
    console.log('Validating html...')

    try {
        const response = await fetch('https://validator.w3.org/nu/?out=json', {
            method: 'POST',
            headers: {
                'Content-type':
                'text/html; charset=UTF-8'
            },
            body: html
        })
        const data = await response.json();

        // convert "<" and ">" to html entities within messages.extract

        data.messages.forEach(message => {
            message.extract = message.extract.replace(/</g, '&lt;').replace(/>/g, '&gt;')
            // remove /n
            message.extract = message.extract.replace(/\n/g, '')
        })
    
        console.log('Validation complete.')
        
        return data;
    }catch(err) {
        console.error(err)
    }
}
```

The above server side code handles the POST request and sends the data to the API. The API returns a JSON object with the results. There was an issue with the received which turned line breaks and spaces into symbols. I wrote some code to replace these symbols with the correct characters.

The HTML renders the result as follows: 

```html
{{#if validatorMessages}}
    <div>
        {{#if (lt validatorMessages.messages.length 1)}}
            <h3>Your HTML has no issues. Good job!</h3>
        {{else}}
            <h3>{{validatorMessages.messages.length}} issues found</h3>
            <ul class="validator__results">
                {{#each validatorMessages.messages}}
                    <li>
                        {{#if (eq this.type "warning")}}
                            <p class="validator__results__status message--warning"> 
                                <i class="fa-solid fa-triangle-exclamation"></i>
                                {{this.type}}
                            </p>
                        {{else if (eq this.type "error")}}
                            <p class="validator__results__status message--error">
                                <i class="fa-solid fa-circle-xmark"></i>
                                {{this.type}}
                            </p>
                        {{else if (eq this.type "info")}}
                            <p class="validator__results__status message--success">
                                <i class="fa-solid fa-circle-info"></i>
                                {{this.type}}
                            </p>
                        {{/if}}
                        <h3>{{this.message}}</h3>
                        <pre>{{{this.extract}}}</pre>
                    </li>
                {{/each}}
            </ul>
        {{/if}}
    </div>
{{/if}}
```

<img src="images-sasja/validator.gif" alt="Checklist component">

## 😄 Appclusive checklist walkthrough

When making an app about an accessability checklist, it's important we follow the checklist ourselves. Together with Maijla I went through the checklist to make sure the app is as accessible as possible.

There are a couple of things I did, listed below: 

### 🔍 Validation

To make sure all html in the app is valid, I used the w3c html validator to validate all html. Using this, I found several warnings and errors. Most of which were about certain elements sitting inside `<label>`s and `<a>`s. I fixed these by either adjusting the structure of changing elements to `<span>`s.

### 🕶️ High contrast

Another task on the list was to check the app using high contrast mode. There were a couple of things that didn't quite work well yet. Such as the level select on the project creation page. This was made in such a way that the only way to know if something was selected, was by color. I changed this by adding a checkmark icon.

<img src="images-sasja/project-create.png" alt="Checklist component">

### 👓 200% zoom

To check if the app was still usable at 200% zoom, I zoomed in on the app. I found that the app was still usable, which was good.

### ⌨️ Skip to content

While navigating the app several times using my keyboard, I found out that going though the nav and project details every time was getting quite repetitive. I added a skip to content button that would skip the nav and project details and go straight to the content.

<img src="images-sasja/skip-content.png" alt="Skip to content button">

### 👂 Screen reader

To create an inclusive experience, I tested the app using a screen reader. There were several things being read double, or too many things being read. I fixed this by adding `aria-label`s to certain elements.

For example, This is an aria label from a project card: 
    
```html
aria-label="Project card named {{this.title}}, completion status of {{calcProgress this.completed_checklists this.all_checklists}}%, This project has {{this.all_users.length}} users"
```

Instead of reading through the entire card, it now reads the aria label, which is much more concise.


## ☘️ Other things

Besides doing my own tasks, I also helped out with other tasks and git issues. I applied small fixes to code here and there and worked hard towards a final prototype.

## 🎊 Final presentation client

In thursday 29-06-2023 we had our final presentation. We had to present our app to the client and show them what we had made. We had a presentation prepared and showed them the app. Even though (as always,) a couple of things went wrong and broke during the presentation Sanne seemed very happy with the result and was impressed with what we had made in such a short time. 

You can view the final prototype video [here](https://youtu.be/leBp-F91rkg).

And visit the live demo [here](https://appclusive-production.up.railway.app/)

## 🥳 Final expo

On friday 30-06-2023 we will have our final expo. We will present our app to the teachers and other students. We created a poster for this expo and made fun stickers to (bribe) give away.
