### File naming
All files must be named in kebab-case

Examples:
```
some-component.js
very-long-style-name.less
use-custom-hook.js
```


***


### General rules

* Don't create an external directory for 1-2 file
* Don't create an external file for each function that you have. You may leave it below the component, or combine a bunch of functions in one file.


***


### Component structure

Desription: `directory` | _file.js_

* `components`
    * `bl-<component-name>-component`
       * `src`
         * _index.js_
         * subcomponents (it could be file or directory, depends on counts of file.
         * `helpers`
           * here must be all files which you use to decompose your logic. Some utils/constants/hooks/etc.
         * `lib` (all files inside must be compressed)
           * _\<library-name\>.js_ 
           * `<library-name>`
             * _lib-file-1.js_ 
             * _lib-file-2.js_ 
       * `styles`
         * _index.less_
         * _another-styles.less_
       * _.gitignore_
       * _README.md_
       * _component.json_
       * _thumbnail.png_ 