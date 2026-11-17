## What does this commit do?

We know from the designs and hard-coded implementations of the pages in site that some of them have a yellow gradient and some do not. This commit makes the presence of the yellow gradient be toggleable per page from the TinaCMS visual editor.

## Adding a gradient component
To keep this commit backwards compatible with the existing pages, we're going to implement a new component for displaying the yellow gradient and leave the previous implementation alone. 

**`src/components/Gradient.astro`**
```astro
---

---

<style lang="scss">
  @use '../styles/abstracts' as *;
  .with-gradient {
    position: absolute;
    z-index: -1000;
    top: 0;
    left: 0;
    background-image: $page-top-gradient;
    background-repeat: no-repeat;
    background-size: 100% $page-top-gradient-height;
    min-height: 100dvh;
    min-width: 100dvw;
  }
</style>

<div aria-hidden="true" class="with-gradient"></div>
```

We're still pulling scss values from the abstract to make it work - same values as we used previously early in the BeyondCSS course with Kevin.

To add this component to the PageBody:  

**`src/components/islands/PageBody.astro`**
```diff
---
import Blocks from '../blocks/Blocks.astro';
+import Gradient from '../Gradient.astro';
import type { CmsPage } from '../../lib/tina/data';

interface Props {
...
const blocks = (data?.blocks ?? []).filter((b) => b !== null);
---

+{data?.withGradient && <Gradient />}
{data && <Blocks data={blocks} />}
```

This is going to come in from TinaCMS as a property on page slug, so we need to add it to the Page collection schema.  

**`tina/collections/page.ts`**
```diff
...

      description:
        "Shown in the browser tab and search results — not on the page itself. To change the heading visitors see at the top of the page, edit the Headline of the page's Hero block (if it has one) in Page Sections below.",
    },
+   {
+     name: 'withGradient',
+     label: 'Show gradient',
+     description:
+       'Include background gradient at the top of the page (must force refresh)',
+     type: 'boolean',
+   },
    {
      type: 'object',
      list: true,

      templates: [dividerBlockSchema],
    },
  ],
  defaultItem: () => {
    return {
+     withGradient: false,
    };
  },
};
```

And let's add it to our showcase page so we can see it work in the visual editor!

**`src/content/pages/showcase.mdx`**
```diff
---
seoTitle: Showcase
+withGradient: true
blocks:
  - withPadding: true
    _template: divider
```