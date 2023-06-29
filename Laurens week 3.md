> 12-06-2023 - 16-06-2023

During week 3 of the project, I primarily worked on making our pages dynamic based on data from our database. I worked together closely with Maijla on this. First we added actual functionality to the create project page. Anyone can now create a project and it will be added to the database. This project still needs to be paired to a user id, but this will be done in the future.

Afterwards, I went to work on making the actual checklist pages per project and category. Before, all checklist items were shown on one route; `/checklist`. I started by making this route dynamic (`/project/:projectId`). This way, each project has its own checklist. In this state, all checklist items are shown at once but we wanted to divide these items into seperate categories.

To only query data from a given category, a query paramater can be inserted into the url as follows: `/project/:projectId?category=:category`. The category string is converted to it's corresponding category id, which is then used to query the correct data from the database. Below is the SQL query used to get all checklist items from a given category (thanks to Maijla).

```sql
SELECT wi.*, pc.is_completed
FROM wcag_item AS wi
LEFT JOIN project_checklists AS pc ON pc.wcag_item_id = wi.wcag_item_id
WHERE parent_id = ${parent_id}
AND pc.project_id = ${project_id}
```

In this code, `parent_id` and `project_id` are replaced with the function's parameters.

Later on in the week, I also inserted the wcag guidelines category page (which Sasja had made) into the flow of the application. This way, when clicking on a project, the category page is first shown rather than a checklist page. This page still had to be made dynamic, based on data from our database. After Maijla wrote the SQL query to get all the necessary data, I went ahead and implemented it into the page. I think this has really made the application feel more complete, because rather than a singulat static page, contents of each page are now dynamically generated for every different project. Below is a picture of the categories page with dynamically generated data.

<p align="center">
	<img src="images-laurens/s3-dynamic-categories.png" alt="dynamic categories page">
</p>

### Code review

This week, I held a code review with Robert. I didn't really have any questions beforehand but I thought it would still be useful to see other's progress and have Robert take a look at my code. Robert was happy with the progress we made. The only remark he had on our code was that it may be too divided for the scope of the project. In larger projects it may make more sense to divide your code as much as we do, but for this project it may be a bit overkill. Since we've already divided our code this much (and it's not really a bad thing), we decided to keep it this way.

## [Week 4](<Laurens week 4>)
