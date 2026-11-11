Before we try to tackle editing pages from the Pages collection, let's look at the other smaller collection and deal with it first. Understanding how each individual Article can be edited with the Visual Editor is a good in-between step from the Global Config before we tackle the Pages.

## What does this commit do?
This commit will allow admin users to edit each Article with the visual editor which is easier to find and more intuitive to use than digging through the Tina menus to find and edit the articles using "Edit in Admin" panels. Also, the About the Author will be editable on each Article in the visual editor as well (with changes saved to the Author in the Authors Collection).

This requires a pretty big refactor of the `src/pages/articles/[...slug].astro` because we need to add and register a TinaIsland for communicating the real-time edits in the visual editor to the rendered components.

## Adding TinaFields to the AboutTheAuther component
Starting from the smallest component and working up to the biggest, we need to add TinaFields to the AboutTheAuthor component. In order for the TinaField to work, we need to refactor the props to be a CmsAuthor instead of name, image, and description individually. It is necessary for binding the TinaField using the tinaField helper function to extract the required metadata object from our data structure. When passed in individually, the metadata is lost (we will come back to this later when we are in a spot where it was a bummer to refactor to pass an entire object).

**`src/components/AboutTheAuthor.astro`**
```astro
---
import { tinaField } from '@tinacms/astro/tina-field';
import type { CmsAuthor } from '../lib/tina/data';

interface Props {
  author?: CmsAuthor | null;
}
const { author } = Astro.props;
---

<aside class="flow">
  <h2 class="fs-500 fw-semi-bold">About the author</h2>
  <div class="author">
    <img
      class="border-radius-2"
      src=`${author?.image}`
      alt=""
      data-tina-field={tinaField(author, 'image')}
    />
    <div>
      <h3
        class="fs-600 fw-semi-bold"
        data-tina-field={tinaField(author, 'name')}
      >
        {author?.name}
      </h3>
      <p
        class="clr-neutral-300"
        data-tina-field={tinaField(author, 'description')}
      >
        {author?.description}
      </p>
    </div>
  </div>
</aside>
...
```

Now that we made that change, we like to think that the About the Author section of each Article would be editable from the Visual Editor, but we are disappointed! All we did is create instructions for how data is injected into the view on each update from the editor, but without a TinaIsland, no updates will be sent.


## Back to TinaIsland
Recalling the major surgery we had to do before we could hook up the SiteHeader and SiteFooter components into visual editing, we will need to do the same here. This one is a little trickier because we are not just adding TinaIslands to the BaseLayout to wrap around existing components, we need to create a component that will be the wrapper for the ArticleBody and register that with Tina as an island and then create a new layout to slot in the island. It will be made clear in the code.  

Knowing that we will need a new TinaIsland means that we will have to address the layout. No better place than the page in src/pages for the slug for each article.  

**`src/pages/articles/[...slug].astro`**
```astro

```


