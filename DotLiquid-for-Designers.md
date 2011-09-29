DotLiquid is intended to be as compatible as possible with the original Liquid syntax. With this in mind, we don't maintain our own template syntax documentation page; we refer you to the original [Liquid for designers](http://github.com/Shopify/liquid/wiki/Liquid-for-Designers) page on the Liquid GitHub page:

<http://github.com/Shopify/liquid/wiki/Liquid-for-Designers>

Any (known!) differences between DotLiquid and Liquid template syntax are noted below.

## Line breaks

To suppress the line break that would normally follow the end of a tag, you can use a hyphen ("-") just before closing the tag. For example:

    <ul>
    {% for item in user.tasks -%}
      <li>{{ item.name }}</li>
    {% endfor -%}
    </ul>

will result in the following output, without extra line breaks:

    <ul>
      <li>Documentation</li>
      <li>Code comments</li>
    </ul>