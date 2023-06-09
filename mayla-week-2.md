A lot of progress has been made during our second week. We were kind of focused on the mobile design during the first week, and in the end we did not really agree on what it was really supposed to look like. So on monday and tuesday we wanted to focus on the design for the last time and then to just let it go. Instead of getting stuck on a design, I felt as if it would be better to just 'design' along the way.

<img src="images-mayla/mobile_design-look_and_feel.png" alt="Look and feel of mobile design" width="500px">

I split the team into little groups of design and development and assigned tasks to people so they had something to focus on. I noticed this method or strategy works pretty well for us, especially since we work in components. 

---

## 🤓 Getting started with the back-end

During the first week one of the teachers (JOOST) did not want to provide the API with us, so we felt kind of stuck on the backend. Vasilis suggested we scrape a website of its contents and use said content within our app. That way we do not have to be dependent on an external source, but can use our very own database (api). Nina went ahead to scrape [this site](https://www.a11yproject.com/checklist/) (suggested by Vasilis), and Laurens and I worked on creating a database structure while the others conintued working on front-end components. In the image below you can see our initial sketch of the database structure:

<img src="images-mayla/db_structure.jpg" alt="Database structure" width="500px">

Once we were satisfied with our little structure, we discussed which database to use. Laurens and I quickly agreed that we did not want to use MongoDB since we both prefer SQL more. So the next question was: MySQL or Postgresql? I am more familiar with MySQL and use it on a daily basis for work, so I had a preference for using MySQL, but considering the fact that not everyone has MySQL running on their system, I thought it would be better to use Postgresql with Supabase. This way the entire team can access the database (and it's free ofc).

After Nina was done yoinking all the content from [this site](https://www.a11yproject.com/checklist/), I wrote an insert function to quite literally insert all content in the database so we did not have to do this manually. After inserting all the data I created a Model to retrieve said data from the database, so it could be used in our application (it was hard-coded dummy data at first).

<img src="images-mayla/db-wcag_example.png" alt="Database content" width="100%" height="auto">

```js
/**
 * 
 * Async function to retrieve a list of WCAG items based on category parent id
 * 
 * @returns list of WCAG categories
 */
async function listWCAGItemsByParentId(parent_id) {

    try {

        if (parent_id == 0)
            return [];

        const wcagItem = await sql`
            SELECT wi.*, pc.is_completed
            FROM wcag_item AS wi
            LEFT JOIN project_checklists AS pc ON pc.wcag_item_id = wi.wcag_item_id
            WHERE parent_id = ${ parent_id }
        `;

        return wcagItem;
        
    } catch (error) {
        console.log(error);
        return [];
    }
}
```

I showed Sasja and Laurens how the models worked and made sure to write clear explanatory comments. Once I was done with the WCAG model, I created models for the other tables in our database. Nina was working on the login/registration/authentication functionality of the app at the same time. Once she was done, we kind of merged the two together to make sure the authentication etc would work together with the database models rather than a dummy json file.

Besides handling the database and back-end related tasks, I once again provided helped where I could and was needed.