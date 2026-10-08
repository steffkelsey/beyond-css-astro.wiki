## What does this commit do?

Entering the world of visual editing with TinaCMS and Astro, we're going to tackle making the Site Header and Site Footer editable. This task lets us see all the components necessary to hook into the TinaCMS visual editor and the result is that we can  
1. add, edit, and remove items from the primary navigation (About, Contact, Articles)
2. change the order of the items in the primary navigation
3. add, edit, and remove items from the social links menu (Icon Buttons leading to twitter, insta, etc)
4. change the order of the items from the social links menu

We also have to make a couple of changes to the styles to keep the sticky nav from breaking.

## New (to us) Tina components for visual editing  
In order for the Tina Admin panels to know that a page has items that can be clicked to edit in visual editing, we must add and register `TinaIslands`. And inside a TinaIsland, we need to connect TinaFields to the incoming data. For details on how data flows through the when using Tina with Astro, [read the docs on setting up Visual Editing with Astro](https://tina.io/docs/contextual-editing/astro).

## Create a collection for global config
First, we need to create a Tina Collection to define the fields that will populate our Admin panels and be the data model that flows to our UI when static assets are generated. 

**`tina/collections/global-config.ts`**
```typescrit
import type { Collection } from 'tinacms';
import type { CmsConfigSocialLink } from '../../src/lib/tina/data';

export const GlobalConfigCollection: Collection = {
  name: 'config',
  label: 'Global Config',
  path: 'src/content/config',
  format: 'json',
  ui: {
    global: true,
  },
  fields: [
    {
      name: 'seo',
      label: 'Site Identity & SEO',
      description:
        'Site-wide identity. These values appear on every page — the Site Name is shown in the header navigation and used as the default browser title; the Description is the default for search results and social shares.',
      type: 'object',
      fields: [
        {
          name: 'title',
          label: 'Site Name',
          type: 'string',
          required: true,
          description:
            "Shown in the header navigation on every page. Lives in Global Config because it's the same site-wide — each page sets its own browser title via the Meta Title field on the page, and this Site Name is used as the fallback if a page is ever missing one.",
        },
        {
          name: 'description',
          label: 'Default Meta Description (SEO)',
          type: 'string',
          required: true,
          description:
            'Default description shown in search results and social-sharing previews when a page does not provide its own.',
        },
        {
          name: 'siteOwner',
          label: 'Site Owner (shown in footer)',
          required: true,
          type: 'string',
          description:
            'Your name or company name. Displayed in the site footer.',
          ui: {
            defaultValue: 'Your name here',
          },
        },
        {
          name: 'logo',
          label: 'Logo',
          type: 'image',
          description: 'Shown next to the Site Name in the header navigation.',
        },
      ],
    },
    {
      name: 'nav',
      label: 'Navigation Menu',
      description:
        'Links shown in the header navigation. Reorder, add, or remove items below. The Site Name shown to the left of these links is set in Site Identity & SEO above.',
      type: 'object',
      list: true,
      ui: {
        itemProps: (item) => {
          return {
            label: item.title,
          };
        },
      },
      fields: [
        {
          name: 'title',
          label: 'Link Label',
          description: 'The text shown in the nav for this link.',
          type: 'string',
          required: true,
        },
        {
          name: 'link',
          label: 'Link URL',
          description:
            'Where this nav item points (e.g. /about or https://example.com).',
          type: 'string',
          required: true,
        },
      ],
    },
    {
      name: 'socialLinks',
      label: 'Social Links',
      type: 'object',
      list: true,
      ui: {
        itemProps: (item: CmsConfigSocialLink) => {
          return {
            label: item.title ?? '',
          };
        },
      },
      fields: [
        {
          name: 'title',
          label: 'Title',
          type: 'string',
        },
        {
          name: 'link',
          label: 'Link',
          type: 'string',
        },
        {
          name: 'icon',
          label: 'Icon',
          description:
            'Any icon from the /public/images folder or subfolders eg: /images/instagram.svg',
          type: 'image',
        },
      ],
    },
  ],
};
```

**`src/components/PrimaryNavigation.astro`**
```astro
---
const { label, id, class: className, ...rest } = Astro.props;
---

<nav {id} aria-label={label} class:list={[className]} {...rest}>
  <ul class="nav" {...rest}>
    <slot />
  </ul>
</nav>

<style lang="scss">
...
</style>
```
