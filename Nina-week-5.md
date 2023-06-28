This week marks the last week of this project. We started the week off with a stand-up (as we do every day). I started working on the project join page. The functionality was already there, but the page was just an input and a button.. 

![join project page](https://github.com/ChrisvanHvA/Appclusive/assets/89778503/3521fdc0-a0a4-4dff-91b4-ff34faaf0115)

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