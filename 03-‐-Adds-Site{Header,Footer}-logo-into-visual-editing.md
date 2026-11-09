## What does this commit do?

This small commit makes it so the Admin user can change out the logo in the SiteHeader and SiteFooter components. Think of it like reinforcement learning for when and how to use a TinaField. The end result is that the admin user navigates to any page through the Admin portal (eg: Home page [here](http://localhost:4321/admin/index.html#/~/)), they can click on the logo and see controls for selecting a new image from the uploaded images to be the logo.

## Change the LogoLink component to contain a TinaField
Starting from the component first before dealing with the parents, we need to add a TinaField to the img tag in the LogoLink component.

**`src/components/LogoLink.astro`**
```astro
---
import { tinaField } from '@tinacms/astro/tina-field';
const { seo, nameOfSite = 'Food Fun Travel', ...rest } = Astro.props;
---

<a href="/" {...rest}>
  <img
    aria-hidden="true"
    src={seo?.logo}
    alt=""
    {...rest}
    data-tina-field={tinaField(seo, 'logo')}
  />
  <p class="visually-hidden">{nameOfSite}</p>
</a>
```

## Updating SiteFooter to pass the `seo` prop

**`src/components/SiteFooter.astro`**
```astro
...
const { config } = Astro.props;
const seo = config?.seo ?? null;
const nav = (config?.nav ?? []).filter(
  (item) => item !== null && item?.link !== '/',
);
const socialLinks = (config?.socialLinks ?? []).filter(
<footer class="site-footer">
  <div class="container flow">
    <div class="site-footer__inner">
      <LogoLink {seo} />
      <PrimaryNavigation label="footer navigation" class="ml-auto-bp-small">
        {
...
```

And similarly the SiteHeader is also changed to pass the `seo` prop to the LogoLink.

Are we feeling better about TinaFields? Can be quick when the rest is already in place.
