## zip

> Create a zip file out of one or more files

* Default: `zip <name of zip>.zip <name of file>`
* Folder: `-r <folder>.zip <name of dir`
* Removes MacOS resource files: `-X`
* Put everything at parent: `-j`

## Conditionals

```bash
if [ "$NODE_ENV" = "development" ] ; then npm run build-dev ; elif [ "$NODE_ENV" = "test" ] ; then npm run build-qa ; else npm run build ; fi
```