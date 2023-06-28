The week of creating our site into an actual tool! During our third week we (mostly Laurens and I) focused on making sure all content would be rendered dynamically and that data would be validated and sanitized before DB insertion. I did plenty of other stuff too, but I forgot and they were not as cool or exciting as the things I'm about to share here.

---

## 🫀 Setting up models and controllers

Previous week I had started on the models. Since it was now time to *actually* retrieve usable data that we could work with, we could not just rely on simple calls to the database. We needed to manipulate our data! The way I learned the whole object-oriented programming concept (or however you wanna call it), is that you retrieve your data (from database or api) from a model and then manipulate it in a controller function when needed. In our case, we needed quite a lot of data to pass along to our template, including data from different tables with specific parameters, but also performing calculations based on the fetched data. In the code below you will see an example of our `createFullProjectOverview` function, which basically creates one big object containing all the project data including project users, all corresponding checklists and much more!

```js
/**
 * Creates a full project overview with checklist data
 *
 * @param wcagCategory: Object - The WCAG category object
 * @param projectId: Number - The ID of the project
 * @returns Object - The project information
 */
const createFullProjectOverview = async (wcagCategory, projectId) => {
    const wcagItems = await ProjectChecklistModel.listChecklistItems(
        wcagCategory.wcag_id,
        projectId
    );

    const projectInfo = await ProjectModel.getProject(projectId);

    const { all_checklists, completed_checklists } =
        calcTotalProgressByItems(wcagItems);

    projectInfo.all_checklists = all_checklists;
    projectInfo.completed_checklists = completed_checklists;

    const allProjectUsers = await ProjectUserModel.listProjectUsers(projectId);

    projectInfo.all_users = allProjectUsers;
    projectInfo.checklist_data = wcagItems;

    return projectInfo;
};
```

## ✅ Sanitizing data

Since I have primarily been focusing on assisting the team and setting up the back-end, I figured it would be nice to 'learn' something new. During a code review with Robert earlier, he asked if we were sanitizing our data at all. The only 'sanitizing' we were doing by then was checking if values were not undefined or 0. Since we have several POST actions, I decided to look into sanitizing the data before calling any insert functions.

A simple `nodejs sanitize input` Google search quickly led me to a [Stackoverflow post](https://stackoverflow.com/a/46719000) where someone was talking about using the [express-validator](https://express-validator.github.io/docs/) to validate and sanitize. I read the documentation and got started with the implementation. The syntax below express-validator allows you to validate input before getting to the 'real' part of the insert (its basically middleware lol)

```js

router.get('/', 
[
    body('first_name')
        .trim()
        .notEmpty()
        .withMessage('Please fill in a name'),
  ],
async (req, res) => {
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
        return res.status(400).json({ errors: errors.array() });
    }

    res.render('404', {
        ...res.locals,
        title: 'Page not found'
    });
});
```

Super cool! However, as you can see, checking one input costs you 5 lines of code. And, this way of implementing the validator is super inefficient; I would have to provide (and know) all the input name attributes and provide my validators for them on every POST route that we have. A lot of work, crazy amount of code and duplicates! So, I created some middleware for it.

To make it more dynamic, I created a `validationChecks` array containing all known required inputs and what we would like to check. Additional to this, I added `.if(body([[inputName]]).exists())` this statement to make sure the middleware only handles and validates the input names that are relevant for it's POST data. By providing this array as middleware, the middleware basically goes through it and grabs what is needed. Next, I created a function that would handle whatever error messages the validationChecks would return and have it create a custom object with data for the new render. 

```js
const handleValidationErrors = (render, extraParams) => (req, res, next) => {
    const errors = validationResult(req);

    if (!errors.isEmpty()) {
        console.error('errors found');

        let errorFields = {};

        errors.array().forEach((error) => {
            errorFields[`${error.path}-error`] = error.msg;
        });

        if (extraParams) {
            errorFields = { ...errorFields, ...extraParams };
        }

        errorFields['general-form-error'] = 'One or multiple fields were not filled in correctly.';
        console.error(errorFields);

        return res.render(render, errorFields);
    }

    next();
};
```

The code above would (for example) create the errorFields object like this `{ 'first_name-error': "Please fill in a name!" }`, and in our HBS, we would check whether or not the `first_name-error` is available and display the error message.

```html
<fieldset class="form__section {{#if first_name-error.length}} form__error {{/if}}">
    <label for="first_name">First Name <span class="required">*</span></label>
    <input
        aria-describedby="first_name-error"
        type="name"
        name="first_name"
        id="first_name"
        placeholder="First Name"
        data-input-type="first_name"
        required
    />
    <!-- HERE!!!! -->
    <label id="first_name-error" class="message message--error {{#unless first_name-error.length}}hide{{/unless}}"><i class="fa-solid fa-triangle-exclamation"></i> {{first_name-error}}</label>
</fieldset>
```

## 💣 Insane query

Idk I just wanted to show this humongous SQL query Laurens and I came up with to retrieve all the Project data we needed on the dashboard page, without manipulating the data after the initial call or having to perform any extra calls!

```sql
SELECT p.*, pu.user_id,
    (SELECT COUNT(*) FROM project_checklists WHERE project_id = p.project_id) AS all_checklists,
    (SELECT COUNT(*) FROM project_checklists WHERE project_id = p.project_id AND is_completed = TRUE) AS completed_checklists,
    (
        SELECT json_agg(json_build_object(
            'first_name', u.first_name,
            'insertion', u.insertion,
            'surname', u.surname,
            'full_name', CONCAT_WS(' ',
                u.first_name,
                NULLIF(u.insertion, ''),
                u.surname
            ),
            'profile_pic', u.profile_pic
        ))
        FROM project_users AS pu
        LEFT JOIN users AS u ON u.user_id = pu.user_id
        WHERE pu.project_id = p.project_id
    ) AS all_users,
    (CASE
        WHEN (SELECT COUNT(*) FROM project_checklists WHERE project_id = p.project_id AND is_completed = TRUE) = 0 THEN 'New'
        WHEN (SELECT COUNT(*) FROM project_checklists WHERE project_id = p.project_id AND is_completed = TRUE) = (SELECT COUNT(*) FROM project_checklists WHERE project_id = p.project_id) THEN 'Done'
        ELSE 'In Progress'
        END) AS status
FROM project_users AS pu
LEFT JOIN projects AS p ON p.project_id = pu.project_id
LEFT JOIN project_checklists pc ON pc.project_id = p.project_id
WHERE pu.user_id = ${userId} AND p.project_id IS NOT NULL
GROUP BY p.project_id, pu.user_id
ORDER BY p.updated_at DESC NULLS LAST, p.project_id DESC;
```