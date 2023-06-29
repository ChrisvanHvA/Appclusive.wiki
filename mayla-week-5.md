The final week of the Meesterproef has arrived! We have worked hard (and a lot) these past few weeks to create something wonderful. I want to take the opportunity here to express how much I enjoyed working on Appclusive with my team. Not only did we have a fun project to work on, but we were allowed to work on it together as one big group of friends! Our client Sanne was very sweet and helpful too and allowed us to use our creativity freely. 

I am very proud of all that we have accomplished and achieved within these very short 5 weeks. We have gone through the entire design and development phase without any issues, fights or arguments. I think we all complimented each other very well, resulting in a balanced workload and eventually a finished product.

During the final week I caught up on the tasks I was not able to work on last week due to personal schedule conflicts. One of the 'big' tasks was to create a messaging system we could use throughout the app to provide feedback to our users. Other than that I worked along side the team fixing bugs where needed and getting the product ready for our final delivery meeting with Sanne.

---

## Joining a project and assigning members

Together with Laurens we created a way for users to join projects and also assign users to tasks! Laurens came up with the idea to provide projects with an invite code, or a room code. This code can be shared with other users. In the database Laurens set up a function that generates a 6-character invite code, meaning each time a user tries to join with a certain code, we can check via the database which project the code belongs to.

After joining the project, we wanted to offer admin users (or project managers) the ability to assign tasks to other project users. We had been postponing this feature as we felt like other things were more important. But because we had time to spare, we decided to impliment it. It was rather easy, but did require a lot of code. One of the things we stumbled upon was the realization that we wouldn't be able to do this without client-side javascript (at least not within our given timeframe). Assigning users happens via a dialog, but this dialog is not only acitivated via client-side javascript, but it wouldn't know which checklist item you're targeting without a little bit of javascript.

The code is not very exiting, so I won't bore you with it, just know we did a lot!

## System messages

One of the rather important 'features' is the way we handle our errors. We followed the guidelines of the WCAG category "Forms" and looked at how we should handle our errors. One of the things they mentioned is how our messages should be clear, but they also shouldn't just be indicated by a color (for example: red colored text). We decided to add icons to each error message, to hopefully indicate error messages in a more visually appropriate way. Another thing we did was to make sure users (especially for screenreaders) know which error message belongs to which input by using the `aria-describedby="id_of_error_label"` aria-attribute.

So, first things first, I created a little controller to store our messages. As mentioned in the recap of the previous week, we had already incorporated some kind of error handling when it comes to inserting data into our database. But we did not have any other way of providing feedback to users. Let's say you joined a project or assigned a member to specific task. After completing the action, it kinda just happens. It works, but that is it. We wanted to find a way to let the user know that it *actually* worked. I decided to call it system messages rather than error handling or feedback messages.

In the controller, I stored an object of messages containing some data:

```js
this.messageObjects = {
    '1': {
        'message': "Successfully saved",
        'message_class': `${this.messageClass}success`,
        'type': ['success','saved']
    },
    '2': {
        'message': "Something went wrong",
        'message_class': `${this.messageClass}error`,
        'type': ['generic_fail']
    }
}
```

As you can see in the example above, each message can be accessed by it's key. The message object itself then contains a type of strings wrapped in an array. The idea is that you could have two or multiple feedback messages related to the same thing. For example: user creation was successful or user creationd failed! Based on the server logic, we could then get the message based on it's types. I created the following function to do so:

```js
getMessageKeyByType(...searchStrings) {

    // Default: something went wrong
    let messageKey = 2;

    const keys = Object.keys(this.messageObjects);

    for (let i = 1; i <= keys.length; i++) {
        const key = keys[i];
        const messageObj = this.messageObjects[key];

        const hasAllStrings = searchStrings.every((searchString) => {
            return messageObj.type.includes(searchString);
        });

        if (hasAllStrings) {
            messageKey = key;
            break;
        }
    }

    return messageKey;
}
```

The `...searchStrings` parameter allows us as developers to pass along x amount of parameters to search for (in this case its searching for types!). Now, via server-side we can create a way to pass along a query param in the URL to identify whether or not a message should be shown. I chose the following query param for simplicity: `/path?m=${messageKey}`. With the `getMessageKeyByType` you can get whatever message suits your needs and use it's return value for the query param value, see example below#️⃣

```js
// determine whether or not the db action was successful
const type = updatedAssignees ? 'saved' : 'fail';

// use type to get relevant message based on type
const messageKey = MessageController.getMessageKeyByType(
    'assigned_task',
    type
);

const categoryItem = await WCAGModel.getWCAGCategoryByChildId(checklistId);

// pass the key in query param
return res.redirect(`/project/${projectId}?category=${categoryItem.slug}&m=${messageKey}`);
```

Cool! But that is not all there is to it. Now I had to create a way of being able to actually show the system message. I once again resorted creating middleware. Basically, the middleware has to check whether or not the url contains our specific query param (`m`) and then get the corresponding message based on the passed value. 

```js
const getSystemMessage = async (req, res, next) => {
    const MessageController = new messageController(res.locals.system_message);
    const messageKey = req.query.m ?? null;

    // check if system message has to be shown
    if (messageKey) {
        res.locals.system_message = MessageController.getMessage(messageKey);

    // reset locals
    } else {
        res.locals.system_message = null;
    }

    next();
};
```

The `getMessage` value simply returns the message object by key and stores it into your locals (basically global variables you can access in your templates). Thanks to this little piece of middleware, we can now call a system message whenever we want, since we have the following line in our layout.hbs:

```hbs
<div class="message message--system {{#if system_message}}{{system_message.message_class}}{{/if}} animate animate--slide {{#unless system_message}}hide{{/unless}}">
    <p>{{system_message.message}}</p>
</div>
```

Done! I was quite happy with how I created the system messages, it allows us to call a system message at any given time via URL and even override the message when needed.

## A lot of bug fixes and delivery prep

Throughout the rest of the week I worked on numerous of bug fixes and other issues with my team. We provided each other with a lot of help and guidance where needed. I do think the others *finally* started to (maybe, even if they don't want to admit it) understand why I was kind of harsh or strict with the way I write CSS at first. I eventually let it go because I felt as though it was a constant 1v5 battle. With large scale projects it is important to write efficient and dynamic CSS. Classes are a wonderful little thing for that! But here in CMD they kind of teach you to not use classes as much, which I understand. It is important to know how to write CSS by knowing it's selectors and not being as dependant on classes. But, throughout this project a lot of issues could have been prevented had the CSS been written less specific.

Other than front-end bugs, Laurens and I sometimes had to make small adjustments to our queries every now and then when we discovered a bug or noticed something off. Most of them were solved rather quickly (thankfully).

During our final develivery meeting with Sanne everything that could have gone wrong went wrong. Sasja was unable to share the prototype, meaning someone else had to step in, which was Eva at the time but she did not have the latest changes that Sasja had. Meaning the demo was a little messy. We noticed some bugs and wrote those down to process after the meeting. At first it looked like we still had to fix a lot, but it ended up being a lot of small adjustments such as typos, styling errors etc etc.

I think we ended up creating something great together that looks like a finished product. I think if we had one more week we could've made it even better, but still. Pretty proud of what we have achieved.