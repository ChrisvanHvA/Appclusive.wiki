> 19-06-2023 - 23-06-2023

We as a group, started Meesterproef week 4 by testing out prototype at an actual design firm called [Eend](https://eend.nl/). Eend is an advice and design agency for websites in the public sector. Before our user test, we set up our test plan, some questions we had and made sure everything was ready for use.

When we first got to Eend, in Utrecht, we talked a lot about accessibility in general and Marije's and Robertj- Jan's (our testers) views on the topic. Before we even started out actual test, we learned a lot from their views and opinions. They also gave us some insight on how accessibility is handled in the actual design world. After we gossiped about Vasilis some more, we were ready to start testing.

Robert Jan is the one who actually tested our prototype. We had set up a simple flow for him to walk through, though he didn't need much guiding. First, we had him create a new project. This was simple enough, though he did seem to gloss over the section where you choose a WCAG rating (A, AA, AAA) for the project. After creating a project he was redirected to our WCAG categories page. This page seemed to kind of frighten him because of how many options there were. Later he added that a lot of these categories aren't relevant in certain stages of the design or development progress, so it might be better to group the categories per stage as well.

Inside of the checklist page within a category, it was at least clear to Robert Jan what was happening and what he was supposed to do. There were some minor bugs / unfinished features that he pointed out, but overall he was able to use the checklist without much trouble. Some feedback he gave us was some kind of "category done" screen or modal so it wouldn't feel like a dead end when you complete a checklist. He also pointed out lots of smaller things which were already on our radar, but it was kind of a wake up call for us that we needed to fix these smaller things before working on new bigger features.

The day after the test, we rewatched the test and discussed our plan of action. We started by creating issues according to the MoSCoW method. After our issues were made and assigned, we got back to our regular workflow of designing and coding the website. I went to work on fixing some of the bigger bugs Robert Jan encountered during our test. After these bugs were solved (which took some time), Maijla helped me implement a smaller feature we had planned for a while. When loading a checklist, checked items now get sorted to the bottom of the list. This way, you can easily see what you still need to do.

Later on in the week, I did a check on the accessibility of our own project. To keep track of what stuff I had checked, I used this handy website called Appclusive. After changing some focus and hover states and changing some of the colors here and there, I also updated the sidebar which shows a project's stats and other other metadata. Previously, on mobile, this sidebar was toggled by a button using Javascript. I modified the sidebar so it would be toggled by a checkbox instead. This way, the sidebar is still accessible when Javascript is disabled.

<!-- The rest of this week was dedicated to fixing and finetuning a lot of issues we've had on our todo list for a while now. I discussed the current tab order of certain elements with my team and we decided to change some of it, meaning a small restructuring of the HTML and some CSS to make it visually look the same as before. -->

### Code review

I had this week's code review with Justus, together with Sasja. We mostly discussed what our current focus in the project lies on and if we would have enough time to reach all our goals. After this meeting, we adjusted some our set goals. We've decided to add one more feature to our project, which is adding users to a project. This way, you can work together with other people on a project and share your progress. If we have more time after adding this feature, we'd also like to add assigning tasks to users. However, we'd rather have a finished project with less features than a project with a lot of unfinished features.

On Friday, Sanne visited us at the Theo Thijssen Huis, to give feedback and to check out our little working space :3. We had a short but sweet meeting in which we showcased our progress. Overall we had made steady progress. A big change we made since our last meeting was a simplification of the desktop sidebar. We wanted to have a few options to always be accessible, but the current sidebar was just way too big. Our new sidebar initially shows a few quick actions with icons. On hover, the sidebar expands and shows the full sidebar with labels. Sanne quite liked this because it was a good balance between accessibility and simplicity.

<p align="center">
	<img src="images-laurens/s4-sidebar.png" alt="sidebar with icons">
	<img src="images-laurens/s4-sidebar-expanded.png" alt="expanded sidebar with icons and labels">
</p>

Furthermore, Sanne helped us find some smaller bugs / interactions that weren't completely how they should be. We squashed out these bugs the same day so we could start the next week completely fresh.

After this meeting with Sanne, with rejuvenated energy, we decided to add our single last "big" feature; adding users to a project. Since a lot of the database structure for this feature already exists, it was mostly a matter of connecting the dots. First, I ~~wrote~~ copied a plpgsql function which generates a unique project invite code for each project. This is done in the database rather than the server because it's much easier to avoid duplicates this way. Below is the function.

```sql
DECLARE
  characters TEXT := 'ABCDEFGHIJKLMNPQRSTUVWXYZ123456789';
  bytes BYTEA := gen_random_bytes(6);
  l INT := length(characters);
  i INT := 0;
  output TEXT := '';
BEGIN
  WHILE i < 6 LOOP
    output := output || substr(characters, get_byte(bytes, i) % l + 1, 1);
    i := i + 1;
  END LOOP;
  RETURN output;
END;
```

This generated code then gets stored inside a new column within our projects table. The code can be used to join a project. I also wrote a quick little middleware which checks if a user has access to a project.

```js
import { findRoute } from '../helpers/findRoute.js';
import projectUserModel from '../models/projectUserModel.js';

const ProjectUserModel = new projectUserModel();

const hasAccessToProject = async (req, res, next) => {
	const match = await findRoute(req.originalUrl);
	const projectIdIndex = match.paramNames.indexOf('projectId');
	const projectId = match.paramValues[projectIdIndex];

	if (!projectId) {
		return next();
	}

	const user = res.locals.user;
	const hasAccess = await ProjectUserModel.hasAccessToProject(projectId, user?.user_id);

	return hasAccess ? next() : res.redirect('/not-found');
};

export { hasAccessToProject };
```

## [Week 5](<Laurens week 5>)
