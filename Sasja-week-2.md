# 📅 Week 2

> 05-06-2023 - 09-06-2023

During week 2 we went deeper into writing code for the project. 

## 💻 Code

I continued tweaking the checklist component I made last week. The style of the items now match the mobile design better and together with my teammates we implemented database functionality to the component. The items are now fetched from a database and can be checked off.

```html
    <li class='checklist__item'>
        <form action="/" method="post">
            <input class="checklist__checkbox" type='checkbox' id={{wcag_item_id}} name={{wcag_item_id}} value={{wcag_item_id}} {{#if is_completed}}checked{{/if}}/>
            <label for={{wcag_item_id}}>
                <span></span>
                <div class='checklist__content'>
                    <h4>{{title}} <span>({{wcag_level}})</span></h4>
                    <p>{{{description}}}</p>

                    {{!-- if tips, details --}}

                    <details>
                        <summary>
                            <p>
                                {{>icons/plus}}
                                {{>icons/minus}}
                                Tips & Tricks</p>
                        </summary>
                        <p>{{{tip_description}}}</p>
                        <a class="checklist__source" target="_blank" href={{ref_link}}>Official WCAG website</a>
                    </details>

                    {{#if users}}
                    <div class='checklist__users'>

                        {{#if (gt users.length 2)}}
                        {{#each users}}
                        {{#if (lt @index 2)}}
                        <figure>
                            <img src='https://unsplash.it/40/40' alt='' />
                        </figure>
                        {{/if}}
                        {{/each}}
                        <span>+{{subtract users.length 3}}</span>
                        {{else}}
                        {{#each users}}
                        <figure>
                            <img src='https://unsplash.it/40/40' alt='' />
                        </figure>
                        {{/each}}
                        {{/if}}

                    </div>
                    {{/if}}
                </div>
            </label>
        </form>
    </li>
```

<br>

<img src="images-sasja/checklist-v2.gif" alt="Checklist component" width="500px">

<br>

I also worked on adding some generic reusable classes to the project like styling for buttons and layouts. The checklist page now has a layout matching the original design and changes accordingly to the screen size.

<br>

<img src="images-sasja/checklist-layout.gif" alt="Checklist component" width="500px">

<br>

Besides working on my own assigned tasks I've been quite busy helping my teammates with their code. I set up branches and helped with pulling and merging code. I looked at code structure and helped with debugging.

<br>

## 🖌️ Design & breakdowns

When it comes to design I've worked on creating a couple of breakdowns for different pages with Eva. 

<br>

<img src="images-sasja/breakdown-2.png" alt="Checklist component" width="200px"><img src="images-sasja/breakdown-1.png" alt="Checklist component" width="500px">

<br>

During this week we decided to go to work using a different structure for the WCAG checklist that what we originally planned. We chose to scrape [this](https://www.a11yproject.com/checklist/) website which uses a clearer structure of 16 different categories compared to the original 4.

Because of this, the original design we received from Sanne didn't match the new structure. We decided to create a new separate page with categories which shows up before the checklist page. I went to work creating a desktop design for this page.

<br>

<div style="display: flex; width: 600px;">
    <img src="images-sasja/categories-1.jpg" alt="Checklist component" width="100%">
    <img src="images-sasja/categories-2.jpg" alt="Checklist component" width="100%">
</div>

<br>

Final design:

<img src="images-sasja/categories-3.jpg" alt="Checklist component" width="500px">

<br>

## ❤️ Current prototype

<img src="images-sasja/s2-fin-desktop.gif" alt="Checklist component">