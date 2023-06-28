We started this week of by conducting a user test at [Eend](https://eend.nl/), agency specialised in accessibility in websites. 

Once at Eend, we started with some discussions about accessibility. Marrije and Robert-Jan shared their work experiences and shed light on how accessibility is handled in real-world design scenarios. After that we were ready to start the testing session.

Robert-Jan was the one who was going to test, since he was the one with the most design/development experience. Initially, we asked him to create a new project, which he accomplished without much difficulty. However, he somewhat overlooked the section where he had to select a WCAG level (A, AA or AAA) for the project. Following project creation, he was directed to our WCAG categories page, which appeared overwhelming due to the multitude of options. Robert-Jan suggested grouping the categories based on the design or development stage, as certain categories might not be relevant during specific phases.

Once Robert-Jan reached the category's checklist page, he found it relatively straightforward to understand the purpose and tasks involved. He pointed out a few minor bugs and unfinished features (which we knew about), but overall, he was able to navigate the checklist without significant issues. He provided feedback suggesting the inclusion of a "category completed" screen or modal to avoid a feeling of reaching a dead end after completing a checklist. Additionally, he highlighted several smaller issues that were already on our radar but served as a wake-up call to prioritize fixing these before tackling new, larger features.

The day following the test, we reviewed the recorded session and held a discussion to determine our plan of action. Using the MoSCoW method, we created issues and assigned them accordingly. With our issues documented and assigned, we resumed our regular workflow of designing and coding the website.

![](https://raw.githubusercontent.com/wiki/ChrisvanHvA/Appclusive/images-eva/bereal.jpeg)

---

The rest of the week was all about improving and adding to our prototype. I started with the styling of the project creation page. The functionality was already their but their wasn't much styling added. After that I worked on a piece of feedback Robert-Jan gave. It wasn't very clear what WCAG levels the checklist items were. Mainly because the different levels were all over the place (not grouped by each level), it also was a bit confusing if a checklist category didn't contain all levels. To solve this problem I wrote something in Handlebars that checks the WCAG level of the project, and then displays all of the corresponding items (if there are no items) for each level under the correct heading. I wrote a Handlebars helper that filters the items per level.

```handlebars
<section class="checklist">
    <ol>
        <li>
            <h4>Level A</h4>
            <ul>
                {{#each (filterTasksByLevel tasks "A")}}
                    <li class="checklist__item">
                        {{> listItem isAdmin=../isAdmin pid=../project.project_id checklist=this}}
                    </li>
                {{/each}}
            </ul>
        </li>
        
        {{#if (ne project.wcag_level "A")}}
            <li>
                <h4>Level AA</h4>
                <ul>
                    {{#each (filterTasksByLevel tasks "AA")}}
                        <li class="checklist__item">
                            {{> listItem isAdmin=../isAdmin pid=../project.project_id checklist=this}}
                        </li>
                    {{else}}
                        <li>
                            <p>No tasks found for Level AA</p>
                        </li>
                    {{/each}}
                </ul>
            </li>
        {{/if}}

        {{#if (eq project.wcag_level "AAA")}}
            <li>
                <h4>Level AAA</h4>
                <ul>
                    {{#each (filterTasksByLevel tasks "AAA")}}
                        <li class="checklist__item">
                            {{> listItem isAdmin=../isAdmin pid=../project.project_id checklist=this}}
                        </li>
                    {{else}}
                        <li>
                            <p>No tasks found for Level AAA</p>
                        </li>
                    {{/each}}
                </ul>
            </li>
        {{/if}}
    </ol>
</section>
```
```js
// hbs helper
filterTasksByLevel: function (tasks, level) {
    return tasks.filter(task => task.wcag_level === level);
}
```

This week I also worked on the project settings page. I copied the project creation page, since it had all elements I needed and started to working on updating the project info. 

```js
async update(projectId, updateData) {
    try {
        const { title, description, wcag_level: newWcagLevel } = updateData;

        await sql`
            UPDATE projects
            SET title = ${title ?? sql`title`},
            description = ${description ?? sql`description`},
            wcag_level = ${newWcagLevel ?? sql`wcag_level`}
            WHERE project_id = ${projectId}
        `;

        return true;
    } catch (error) {
        console.error(error);
        return false;
    }
}
```

When you add the possibility to update your project, it's only right to also give the option to delete the project.

```js
async deleteProject(projectId) {
    try {
        await Promise.all([
            sql`DELETE FROM project_users
                WHERE project_id = ${projectId};`,
            sql`DELETE FROM project_checklists
                WHERE project_id = ${projectId};`,
            sql`DELETE FROM projects 
                WHERE project_id = ${projectId};`
        ]);
        return true;
    } catch (error) {
        console.error(error);
        return false;
    }
}
```

The last thing I did this week was adding `multer` so users are able to upload a profile picture to their profile. This feature is definitely not something that makes or brakes our project, but it adds a lot of personality to the users profile.

```js
// imports

const userModel = new UserModel();
const storage = multer.diskStorage({
    destination: (req, file, cb) => {
        cb(null, 'public/uploads/');
    },
    filename: (req, file, cb) => {
        cb(null, Date.now() + '-' + file.originalname);
    }
});

const upload = multer({ storage: storage });

// router.get('/', {});

router.post(
    '/',
    upload.single('avatar'),
    validationChecks,
    handleValidationErrors('settings'),
    async (req, res) => {
        const user = req.user;

        // other route stuff

        if (!req.file) {
            // TODO: handle error
            console.log('No file uploaded');
            return res.redirect('/settings');
        }

        const avatar = req.file.path;
        await userModel.updateProfilePic(user.user_id, avatar);

        return res.redirect('/settigns');
    }
);
```
```js
async updateProfilePic(user_id, profile_pic) {
    try {
        await sql`
            UPDATE users
            SET profile_pic = ${profile_pic}
            WHERE user_id = ${user_id}
        `;
        return true;
    } catch (error) {
        console.log(error);
        return false;
    }
}
```

---

## Code review

At the end of the week I had a code review with Justus. Once again I didn't necessarily had any questions, but thought it was a good idea to get someone else’s opinion on the project. We mainly talked about working in a group and how you should divide and break up tasks.

---

## Reflection

This week was productive and focused on improving our prototype. We conducted a user test at Eend, which provided valuable insights into real-world accessibility scenarios. The test went well, and we received feedback on minor bugs and unfinished features. We reviewed the session and created a plan of action using the MoSCoW method.

I worked on styling the project creation page and addressed feedback by grouping checklist categories based on project phases. I also improved the clarity of WCAG levels in checklist items using Handlebars. Additionally, I updated the project settings page to allow users to modify project information and added the option to delete projects. Lastly, I implemented the ability to upload profile pictures using multer.

I had a code review session with Justus to discuss teamwork and task division. It was a valuable discussion that emphasized the importance of collaboration. Overall, it was a productive week, and I look forward to further progress.