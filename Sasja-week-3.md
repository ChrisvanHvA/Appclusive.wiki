# 📅 Week 3

> 12-06-2023 - 16-06-2023

Week 3 was full steam ahead to get the project as functional as possible.

On monday Sanne gave us some feedback regarding the new designs for the categories page. She was generally happy with the design and gave us the go ahead to start implementing the design. She did however have some feedback regarding the design of the category items, Currently the items only display the title of the category. Sanne suggested to add a description to the items as well. This way the user can get a better understanding of what the category is about. A fun idea she had for the description was to put it on the back of the item. This way the user can flip the item to read the description. We thought that would be a fun idea and decided to implement it. 

<br>

The base structure of the category page has been set up by Chris. I later on joined him and we worked together to get the page as functional as possible.

The categories page is made of two components, the main container component which holds the title and description, and the category item component which holds the category title and description. 

```html

<main class="layout layout__categories">

    {{>pageTitleHeader title=project.title subtitle="Project overview" backBtn=true}}

    <section class="checklist__categories">
        <p>To make things easy, we've grouped the numerous checklist items into categories for you.</p>

        <ol class="categories">
            {{#each categories}}
				<li class="category__item">
					{{>categoryItem categories=../categories projectId=../project.project_id}}
				</li>
            {{/each}}
        </ol>
    </section>

    {{>checklistSidebar title="Project progress" project=project}}

</main>

```
<br>

```html

<label
    aria-label='Info about {{title}}'
    class='category__item__info'
    for='{{toLowerCase title}}flip'
><i class='icon fa-regular fa-circle-question'></i></label>
<input id='{{toLowerCase title}}flip' type='checkbox' />

<a href='/project/{{projectId}}?category={{slugify title}}'>
    <div class='category__item__back'>
        <p>
            {{#if short_description}}
                {{short_description}}
            {{else}}
                {{description}}
            {{/if}}
        </p>
    </div>
    <div class='category__item__front'>
        <i class='icon icon--alt {{icon_class}}'></i>
        <div class='category__item__content'>
            <div>
                <h2>{{title}}</h2>
                <i class='icon fa-solid fa-chevron-right'></i>
            </div>

            <progress
                class='progress'
                value='{{round
                    (multiply
                        (divide completed_checklists all_checklists)
                        100
                    )
                }}'
                min='0'
                max='100'
            ></progress>

            <div>
                <p class='category__acc'>{{round
                        (multiply
                            (divide
                                completed_checklists all_checklists
                            )
                            100
                        )
                    }}%<span>&nbsp;accessible</span></p>
                <p>{{completed_checklists}} / {{all_checklists}}</p>
            </div>
        </div>
    </div>
</a>

```

<br>

The category item component has been created in such a way that it has a front and back side. The front side displays the title of the category, the amount of checklists that have been completed and the progress bar. The back side displays the description of the category. The user can flip the item by clicking on the info icon.

<br>

<img src="images-sasja/cardflip.gif" alt="Checklist component" width="200px">

<br>

Besides working on the category page I was also busy setting up a utility CSS file with some generic CSS classes. This was something we hadn't done yet and I thought it would be a good idea to set it up. This way we can easily reuse some of the classes throughout the project.

Some generic CSS classes were created for items like buttons and page layouts.

<br>

I also spend some time converting our current icon system to use [Fontawesome](https://fontawesome.com/) instead. Before deciding on Fontawesome we used a mix of svg images and svg components which also worked but started getting messy. Fontawesome is a great icon library that has a lot of icons to choose from. It also has great documentation and is easy to use.

I implemented Fontawesome by adding the link to the stylesheet in the head of the document. I then added the icons to the project by using the icon class and adding the icon name to it. 

Icons could then be added as follows: 

```html
    <i class="icon fa-solid fa-chevron-right"></i>
```

This way we no longer have to export icons to svg and import them by hand. We can now simply add the icon class and the icon name to the icon component.


## 📈 Throughout the week

Besides working on my assigned tasks, I was often busy helping my team members with their tasks. This was a great way to learn more about the project and to get a better understanding of the codebase. Most team members work on different branches throughout the week. Often times I would help by connecting my laptop to a large screen and walking through merges with them. This way we could easily spot any merge conflicts and resolve them together.

## 🤔 What's next?

Next week we're going to focus on getting as much done as possible. Since the week after that is the last week of the project, with thursday being the final presentation, we only want to use that week for bug fixes and finishing touches. Currently I've begun working on adding dialog modals to the project. These modals will be used to display information to the user.

<br>

<img src="images-sasja/dialogs.png" alt="Checklist component" width="400px">

<br>

On Monday, we'll also be visiting [Eend](https://eend.nl/) in Utrecht for user testing. We'll be testing our project with a few people to see if they can find their way around the project and to see if they can complete the checklist. We'll be using the feedback we get from the user tests to improve the project.

## ❤️ Current prototype

<img src="images-sasja/s3-fin-desktop.gif" alt="Checklist component">