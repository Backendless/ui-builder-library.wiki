### File naming
All files must be named in kebab-case

Examples:
```
some-component.js
very-long-style-name.less
```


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
         * `lib`
           * `<library-name>`
             * _index.js_ (with compressed sources)
       * `styles`
         * _index.less_
         * _another-styles.less_
       * _.gitignore_
       * _README.md_
       * _component.json_
       * _thumbnail.png_ 