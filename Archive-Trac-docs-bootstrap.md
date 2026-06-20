# Docs Bootstrap

> Legacy Trac archive page imported from `docs_bootstrap`. Source: [https://genapp.rocks/wiki/wiki/docs_bootstrap](https://genapp.rocks/wiki/wiki/docs_bootstrap). Review age, links, and examples before treating as current.

# bootstrap integration

- in development, [cssgrid github branch](https://github.com/ehb54/genapp/tree/cssgrid)

- to use a bootstrap package, add to directives.json
```
    ,"bootstrap" : {
        "package" : "package-name(see table below)",
        "theme"   : "theme-name (currently only for package:bootswatch, see table below)"
    }
```

- supported bootstrap packages:
|| package || themes || notes || link ||
|| genapp || n/a || standard bootstrap 4 || https://getbootstrap.com/ ||
|| material-design || n/a || the material design theme, takes over colors || https://fezvrasta.github.io/bootstrap-material-design/ ||
|| bootswatch || cerulean<br>cosmo<br>cyborg<br>darkly<br>flatly<br>journal<br>litera<br>lumen<br>lux<br>materia<br>minty<br>pulse<br>sandstone<br>simplex<br>sketchy<br>slate<br>solar<br>spacelab<br>superhero<br>united<br>yeti || bootswatch supports a variety of themes, takes over colors || https://bootswatch.com/ ||

## developer's notes

- package_name is the name of the new package (e.g. genapp, material-design, bootswatch)
- put new scss imports into genapp/languages/html5/scss/theme/package_name.scss
- put new npm package.json into genapp/languages/html5/scss/theme/package_name-package.json
- add to genapp/language/html5.json:assembly[]
```
                   ,{
                    "frequency"  : "once",
                    "output"     : "scss/ga-bootstrap-package_name.scss",
                    "inputs"     : [
                                     { "scss/theme/package_name" : "once" }
                                     ,{ "scss/ga-bootstrap-footer.scss" : "once" }
                                   ]
                   }
                   ,{
                    "frequency"  : "once",
                    "output"     : "scss/package_name-package.json",
                    "inputs"     : [
                                     { "scss/theme/package_name-package.json" : "once" }
                                   ]
                   }
```
