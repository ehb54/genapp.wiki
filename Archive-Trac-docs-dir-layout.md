# Docs Dir Layout

> Legacy Trac archive page imported from `docs_dir_layout`. Source: [https://genapp.rocks/wiki/wiki/docs_dir_layout](https://genapp.rocks/wiki/wiki/docs_dir_layout). Active canonical page: [Reference-Directory-Layout](Reference-Directory-Layout).
 Review age, links, and examples before treating as current.

# directory layout

- when generating a genapp application, the genapp tool is run from some directory BASEDIR 
  - the BASEDIR directory must contain, at minimum:
  - a [directives.json](Reference-Directives-JSON) file 
  - a [menu.json](Reference-Menu-JSON) file
  - a subdirectory modules containing a collection of [module files](Reference-Module-JSON)

- the genapp tool $ genapp.pl is run from within the directory and each language LANGUAGE listed in the directives.json file will create output in BASEDIR/output/LANGUAGE

## additional files
- any files in the add/ subdirectory will be copied directly over to the output
- this is useful for additional files such as [images that are needed for the background](Reference-Directives-JSON#style) or possibly [referenced in links in included html or docx](Archive-Trac-docs-file-inclusion)

## advanced usage: language specific overrides [rev 610+]

- during the run of genapp.pl, if BASEDIR/LANGUAGE exists for any language:
  - the BASEDIR/LANGUAGE/directives.json will be *appended* to the BASEDIR/directives.json definitions
  - nb:
    - "languages" tag can not be included in a language specific json
    - json redefinitions of any top level tags will be *replaced*
    - e.g. if BASEDIR/directives.json has "sometag" : "abc" and BASEDIR/LANGUAGE/directives.json has "sometag" : "xyz", the value for "sometag" will be "xyz" for that LANGUAGE
    - this is true regardless of tag contents ( don't fall into the trap that some sub level will be replaced at that sub level )
      - e.g. BASEDIR/directives.json contains a value for "sometag": 
```
   "sometag" : { "abc" : "hi", "def" : "there" }
```
      - and BASEDIR/LANGUAGE/directives.json contains:
```
   "sometag" : { "def" : "not here" }
```
      - the final value for "sometag" seen for this language will be
```
   "sometag" : { "def" : "not here" }
```
  - the BASEDIR/LANGUAGE/menu.json will *replace* the BASEDIR/menu.json for that LANGUAGE
  - any BASEDIR/LANGUAGE/modules/module.json will *replace* the module.json for that module for that LANGUAGE
  - any files and directories BASEDIR/LANGUAGE/add will be copied over to output (this occurs after BASEDIR/add copies, so these will overwrite duplicate files... a warning will be generated if an overwrite occurs
