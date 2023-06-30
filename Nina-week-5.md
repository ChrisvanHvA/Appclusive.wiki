This week marks the last week of this project. We started the week off with a stand-up (as we do every day). I started working on the project join page. The functionality was already there, but the page was just an input and a button.. 

![join project page](https://github.com/ChrisvanHvA/Appclusive/assets/89778503/3521fdc0-a0a4-4dff-91b4-ff34faaf0115)

---

Every project has a unique ID, upon entering this ID on the join project page you can join this project. Currently you have to manually select the ID to copy the ID. A little too much work if you ask me, so I decided to add the ability to copy the ID on click.

![copy ID on click](https://github.com/ChrisvanHvA/Appclusive/assets/89778503/f180d070-899d-4064-853b-71964ae5dd36)

```js
const copyToClipboard = async (e) => {
    e.preventDefault();

    if (!navigator.clipboard) {
        console.error('Clipboard API not available');
        return;
    }

    const inviteCode = e.currentTarget;
    const textToCopy = inviteCode.textContent;

    try {
        await navigator.clipboard.writeText(textToCopy);
        inviteCode.setAttribute('data-tooltip', 'copied to clipboard');
        setTimeout(() => inviteCode.removeAttribute('data-tooltip'), 1500);
    } catch (err) {
        console.error('Error copying INVITE CODE:', err);
    }
};

const inviteCodes = document.querySelectorAll('button.code');
inviteCodes.forEach((inviteCode) => {
    inviteCode.addEventListener('click', copyToClipboard);
});
```

---

Our app already has a search bar, but it doesn't have any functionality yet. I decided to add that. I created a separate search page where a user gets send to when searching for a project and I also added autocomplete, that gives you suggestions based on your project names.

![project search page](https://github.com/ChrisvanHvA/Appclusive/assets/89778503/4a938001-cd5e-41ad-9fda-c45c259b449b)

The autocomplete function I had already written for a [previous project](https://github.com/ninadepina/rijksmuseum-unveiled) in this minor, so I decided to reuse that.

```js
const autocomplete = (input, array) => {
    let currentFocus;

    input?.addEventListener('input', function (e) {
        let autocompleteList,
            autocompleteItem,
            i,
            value = this.value;

        closeAllLists();
        if (!value) return false;
        currentFocus = -1;

        autocompleteList = document.createElement('ul');
        autocompleteList.setAttribute('id', this.id + 'AutocompleteList');
        autocompleteList.setAttribute('class', 'autocompleteItems');

        this.parentNode.appendChild(autocompleteList);

        for (i = 0; i < array.length; i++) {
            if (array[i].toUpperCase().indexOf(value.toUpperCase()) > -1) {
                autocompleteItem = document.createElement('li');

                // checks if the input value is in the array item (if yes, highlights it)
                let suggestion = array[i].replace(
                    new RegExp(value, 'gi'),
                    '<strong>$&</strong>'
                );
                autocompleteItem.innerHTML = suggestion;
                autocompleteItem.innerHTML +=
                    "<input type='hidden' value='" + array[i] + "'>";

                // adds clicked autocomplete item to input and submits the form
                autocompleteItem.addEventListener('click', function (e) {
                    input.value = this.getElementsByTagName('input')[0].value;
                    closeAllLists();

                    const form = input.closest('form');
                    form?.submit();
                });

                // sorts items in the list based on if they start with the input value
                array[i].toUpperCase().startsWith(value.toUpperCase())
                    ? autocompleteList.insertBefore(
                          autocompleteItem,
                          autocompleteList.childNodes[0]
                      )
                    : autocompleteList.appendChild(autocompleteItem);
            }
        }
    });

    input?.addEventListener('keydown', function (e) {
        // autocomplete container (for readability: 'x')
        let x = document.querySelector(`#searchAutocompleteList`);
        if (x) x = x.getElementsByTagName('li');

        switch (e.key) {
            case 'ArrowDown':
                currentFocus++;
                addActive(x);
                break;
            case 'ArrowUp':
                currentFocus--;
                addActive(x);
                break;
            case 'Enter':
                if (currentFocus > -1 && x) {
                    e.preventDefault();
                    x[currentFocus].click();
                }
                closeAllLists();
                break;
        }
    });

    const addActive = (x) => {
        if (!x) return false;
        removeActive(x);
        if (currentFocus >= x.length) currentFocus = x.length - 1;
        if (currentFocus < 0) currentFocus = 0;
        x[currentFocus].classList.add('autocompleteActive');
        // makes sure the active suggestion is always visible
        if (
            x[currentFocus].offsetTop + x[currentFocus].offsetHeight >
            x[0].parentNode.scrollTop + x[0].parentNode.offsetHeight
        ) {
            x[0].parentNode.scrollTop =
                x[currentFocus].offsetTop +
                x[currentFocus].offsetHeight -
                x[0].parentNode.offsetHeight;
        } else if (x[currentFocus].offsetTop < x[0].parentNode.scrollTop) {
            x[0].parentNode.scrollTop = x[currentFocus].offsetTop;
        }
    };

    const removeActive = (x) => {
        for (let i = 0; i < x.length; i++) {
            x[i].classList.remove('autocompleteActive');
        }
    };

    const closeAllLists = (e) => {
        const x = document.getElementsByClassName('autocompleteItems');
        for (let i = 0; i < x.length; i++) {
            if (e != x[i] && e != input) x[i].parentNode.removeChild(x[i]);
        }
    };
};

const searchbar = document.querySelector('#search');
let suggestions = [];

function getSuggestions() {
    const info = document.querySelectorAll(
        'li.card__item.allprojects-card .header__title h3'
    );

    info.forEach((item) => {
        const modifiedContent = item.innerHTML.replace(
            /<span\b[^>]*>(.*?)<\/span>/i,
            ''
        );
        const content = modifiedContent.trim();

        if (!suggestions.includes(content)) {
            suggestions.push(content);
        }
    });
}

getSuggestions();

autocomplete(searchbar, suggestions);
```

---

Since this is the last week of the project I decided to format and clean (if not already done) all of our files. I also changed the structure and look of our landingpage.

![landingpage](https://github.com/ChrisvanHvA/Appclusive/assets/89778503/6e83651f-01c4-4a46-b34a-0270e8bcd9b4)

---

Since it is legally required to give a user the ability to delete their account, I added that.

```js
async deleteUser(user_id) {
    try {
        await Promise.all([
            sql`DELETE FROM users
                WHERE user_id = ${user_id};`,
            sql`DELETE FROM project_users
                WHERE user_id = ${user_id};`,
            sql`UPDATE project_checklists
                SET assignees = array_remove(assignees, ${user_id})
                WHERE ${user_id} = ANY(assignees);`
        ]);

        return true;
    } catch (error) {
        console.error(error);
        return false;
    }
}
```

While I was at it, i also decided to add the possibility to leave a project.

```js
async removeUserFromProject(user_id, project_id) {
    try {
        await Promise.all([
            sql`DELETE FROM project_users
                WHERE user_id = ${user_id} AND project_id = ${project_id}`,
            sql`UPDATE project_checklists
                SET assignees = array_remove(assignees, ${user_id})
                WHERE project_id = ${project_id} AND ${user_id} = ANY(assignees);`
        ]);

        return true;
    } catch (error) {
        console.error(error);
        return false;
    }
}
```

---

## Reflection

This week has been a productive one as we approached the final stages of our project.

To enhance the user experience, I implemented a feature that allows users to copy the project ID with a single click. Previously, users had to manually select and copy the ID, which was quite cumbersome. By utilizing the Clipboard API, I was able to simplify the process and make it more efficient.

Furthermore, I noticed that our app had a search bar that lacked functionality. To address this, I created a dedicated search page where users are redirected when searching for a project. Additionally, I integrated an autocomplete feature that suggests project names based on user input. This not only improved the search functionality but also provided a more intuitive and convenient user experience.

This week , I took the opportunity to organize and clean up our codebase. Additionally, I revamped the structure and appearance of our landing page to make it more visually appealing and engaging.

Overall, this week has been a successful one in terms of making significant improvements to the project. I am pleased with the progress we have made and feel confident that our final deliverable will meet the expectations of our stakeholders.