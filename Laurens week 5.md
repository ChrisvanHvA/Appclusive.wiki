> 26-06-2023 - 30-06-2023

This week, we started out as planned the previous Friday. Me and Maijla first started working on functionality to assign users to specific checklists. To achieve this, we needed quite a lot more code than I had imagined beforehand. A large part of this code was making sure that the information from the database was correctly displayed on the client. We ended up using some client side Javascript to make the "assign modal" data dynamic per checklist item. Otherwise we'd need a seperate dialog for each checklist item, which we thought was too much overhead for a non core functionality.

Also, I was bored so I decided to implement an "updated_at" column per project. This way, projects can actually be sorted based on when they were last updated. Luckily this wans't too hard since Supabase allows us to define triggers and functions which can be executed when a row is updated. This way, we can automatically update the "updated_at" column when a project is updated. To achieve this, I set a trigger inside the project_checklists table which triggers the following plpgsql function:

```sql
DECLARE
    BEGIN
        IF TG_OP = 'INSERT' OR TG_OP = 'UPDATE' THEN
            UPDATE projects
            SET updated_at = NOW()
            WHERE projects.project_id = NEW.project_id;
        ELSIF TG_OP = 'DELETE' THEN
            UPDATE projects
            SET updated_at = NOW()
            WHERE projects.project_id = OLD.project_id;
        END IF;
    RETURN NULL;
END;
```

Later on in the week, I went to work on a lot of the relatively smaller things that still had to be done. For example, I added actualy functionality to the admin role so only project admins can assign users or edit the project. I also fixed a massive oversight which caused checklists to be added, but not deleted when editing a project's accessibility level. This caused projects to sometimes have over 200 checklists even though there are only 64 guidelines in total. In the process of fixing this, I also improved the speed of the project checklist generation significantly. Before, this was done by looping through the guidelines using Javascript. I changed it so it's all done by one (cool) query. The query is as follows:

```sql
INSERT INTO project_checklists (project_id, wcag_item_id, is_completed, assignees)
SELECT projects.project_id, wcag_item.wcag_item_id, false, array[]::integer[]
FROM projects
JOIN wcag_item ON LENGTH(projects.wcag_level) >= LENGTH(wcag_item.wcag_level)
WHERE projects.project_id = ${projectId}
AND NOT EXISTS (
	SELECT 1
	FROM project_checklists
	WHERE project_checklists.project_id = projects.project_id
	AND project_checklists.wcag_item_id = wcag_item.wcag_item_id
)
```

This query adds any checklists to a project if the length of the level is equal to or lower than the project's level. So if the level is `AA`, any checklists with level `A` and `AA` get added. After this, I also improved the deletetion of checklists for if the project's level becomes lower. This query is similar to the one above but I'm still gonna show it off😎

```sql
DELETE FROM project_checklists
WHERE project_id = ${projectId}
AND wcag_item_id IN (
	SELECT wcag_item_id
	FROM wcag_item
	WHERE LENGTH(wcag_item.wcag_level) > (
		SELECT LENGTH(projects.wcag_level)
		FROM projects
		WHERE projects.project_id = ${projectId}
	)
)
```

After this, I was bored so I added a functionality to upload profile pictures to our supabase bucket. A lot of the ground work was already laid down for this by Nina, who had implemented Multer to upload files to the local disk. I just built upon this to upload the file to our bucket. Below is (some of) the code responsible for this.

```js
const saveFileToBucket = async (file, oldPath) => {
	const fileExt = file.originalname.split('.').pop();

	const { data, error } = await supabase.storage
		.from('user_avatars')
		.upload(`${crypto.randomUUID()}.${fileExt}`, file.buffer, {
			contentType: file.mimetype
		});

	if (error) {
		console.error(error);
		return null;
	} else if (data && data.path) {
		if (oldPath) {
			supabase.storage.from('user_avatars').remove([oldPath]);
		}
		return process.env.SUPABASE_AVATARS_BUCKET + data.path;
	}

	return null;
};
```

I am currently in the process of reworking this file so images from disk storage can be saved to the bucket too. Currently, the image is stored in memory and then gets saved to the bucket. Just for future proofing I'd like to make it so images that are stored the disk can be uploaded to our bucket using this same function.

On Wednesday. We decided we wanted to finish the project so we could use the rest of the time to get our documentation in order. We started by picking and choosing which issues we were still going to close. A lot of the day was just loads of smaller fixes, tweaks, features etc. A relatively larger feature I added today was a dark theme. A lot of work for this had already been done throughout the process because of our use of CSS variables. All I needed to do was change some colors here and there and build a script which sets the theme according to choice. This could be done using the CSS `prefers-color-scheme` media query. However, we chose not to use this media query because we want the default theme to be the light theme since that's the theme the application was originally designed in. The theme preference gets stored inside localstorage.

In the final hours of the project, I decided to quickly implement socket.io to update checklists as they are checked in realtime across all clients. The code for this was pretty simple. After setting up a basic rooms system based on the project id and current checklist category, I just needed to emit a socket event whenever a checklist item is checked. This event gets picked up by the server which then emits the event to all clients in the same room. The client then updates the checklist item accordingly. The code for this is as follows:

```js
socket.on('checklist:update', (id) => {
	const checkbox = document.querySelector(`#${id}`);
	const formElement = checkbox.closest('form');
	const isCompleted = formElement.querySelector('input[name="is_completed"]');

	checkbox.checked = !checkbox.checked;

	const newValue = isCompleted.value === 'true' ? false : true;
	isCompleted.value = newValue;
	updateProgress();
});
```

On the server, rooms are managed as follows:

```js
const rooms = {};

socket.on('checklist:join', async (url, userId) => {
	const match = await findRoute(url);
	const category = url.split('category=')[1] ?? null;

	if (
		match.route.path !== '/project/:projectId' ||
		match.paramValues < 1 ||
		!category ||
		!userId
	) {
		return;
	}

	const projectId = match.paramValues[0];

	socket.join(`${projectId}_${category}`);
	socket.room = `${projectId}_${category}`;

	let user = await userModel.getUser(userId);

	if (user) {
		if (!rooms[socket.room]) {
			rooms[socket.room] = [];
		}

		if (user.profile_pic) {
			user.profile_pic = process.env.SUPABASE_IMAGE_BUCKET + user.profile_pic;
		}

		user = { ...user, socketId: socket.id };
		rooms[socket.room].push(user);
	}

	io.in(socket.room).emit('users:update', rooms[socket.room]);
});
```

With the little time I had left, I also made a small component to the project sidebar which shows the users that are currently online in the project. This component is also updated in realtime as users "join" and "leave" the page.

![currently active users component](images-laurens/s5-current-active.png)

The image also shows the user's full name on hover, but the loading state dissapears when I take a screenshot😞.

## [Reflection](<Laurens reflection>)
