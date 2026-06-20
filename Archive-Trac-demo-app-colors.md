# Demo App Colors

> Legacy Trac archive page imported from `demo_app_colors`. Source: [https://genapp.rocks/wiki/wiki/demo_app_colors](https://genapp.rocks/wiki/wiki/demo_app_colors). Review age, links, and examples before treating as current.

# 3. Demo GenApp Application

## d. Modifying *Demo* Application
**Adding User Colors**

Another GenApp's feature is the color control. To enable it, do the following:
  - edit {{{directives.json}}}
  - add a tag
```
    "usercolors"   : "true"
```

The rest is the same as in prior examples:
  - Regenerate ("genapp") the application
      - change to the base directory ({{{[path_to]/demo}}})
      - run {{{genapp}}} from command line
  - [Clear the browser's cache](Archive-Trac-demo-app-cache)
  - Go to {{{http://your-ip-address/demo}}} and try playing with colors (follow steps in the picture below)

   ![demo_site_usercolors.png](https://genapp.rocks/wiki/raw-attachment/wiki/demo_app_colors/demo_site_usercolors.png)

[Previous](Archive-Trac-demo-app-splash) | [Up](Archive-Trac-online-tutorial) | [Next](Archive-Trac-demo-app-recap)
