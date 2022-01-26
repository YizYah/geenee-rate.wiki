![](images/handlebars.gif)

One goal of the `geenee-rate` package is to make it as simple as possible to use [Handlebars](https://handlebarsjs.com/guide/).

The [barbells](https://www.npmjs.com/package/barbells) package is included, making it super easy to handle template files, helpers and partials.

But `geenee-rate` also gives you a lot of built in context to make it easier to create complex file templates quickly.

The context is provided based upon the three types of files contain in [geenee](https://www.npmjs.com/package/geenee) templates: standard, static and dynamic.

Your `.hbs` templates for standard, static and dynamic files are passed a rich context automatically that is derived from your template's configuration and values in a geenee settings file (ns.yml).

The context varies a bit for each of the three types, as specified below.

# Shared Context Elements
## names
`geenee` context includes a `names` object that contains, minimally, these values for naming an instance for a file:
* singular: the name starting with uppercase [useful for a component class, for instance]
* singularLowercase: component [useful for a component instance]
* plural: a pluralized version of `singular`
* pluralLowercase: a pluralized version of `singularLowercase`

For instance, this line in an `.hbs` file:
```
describe('{{names.singular}}', () => {
```
where a current component is "sample" will produce `Sample`.

## General Info
* **nsInfo**: the contents of the ns file for the code base
* **config**: the contents of the config for the template
*  **general**: an object with info that a template can use.  There are a few automatically included items:
    1. If there is a package.json for a code base, then `general.json` will show the contents.  
    
        For instance, `{{general.json.name}}` will show the name of the file.
    2. The current code directory is `general.codeDir`.
    3. `general.settings` shows the contents of the ns file for the template.  That is useful for accessing things such as the static info.

    Other than that, the template developer must request what you want the code base developer to put into `general`. Currently, `general` is not accessed within dynamic context, but it does appear in standard and static contexts.


# Static Context
In addition to the [shared elements above](#shared-context-elements), a static context contains these elements, specified in the ns file for the instance:
* **slug**
* **specs**
* A number of fields about the dynamic hierarchy that can be useful:
    * **sources**: all units.  For each, there is a `sourceConst` which is recommended as a consistent way to refer programmatically to the unit, and `sourceId` if the ns file defines it in a `backend` section.
    * **types**: all types.  For each, there are `typeConst` and `typeId`, analogous to `sourceConst` and `sourceId` for types.
    * **actionTypes**.  For each there is `actionType` and `actions`.  Each action has `actionConst` and `actionId`.

## Example of Static Context

### Step 1: update the config file
For an example, you could create a type called `game`.  Say it's a got a single file type for showing game info.  You can call it `gameInfo`.

```
static:
  game:
    files:
      gameInfo.js:
        name: __slug__Stats
        suffix: 'Stats.js'
        directory: src/games
```

### Step 2: add specs
Decide what you need for each game.  Say you have `owner`, `website`, and `rules`.  So you need to add to a sample nsInfo the specs.  Here's a json version, but normally you'll have a yml form of the same:
```
        game: {
            sample1: {
                slug: "Sample1",
                specs: {
                    name: "Sample1",
                    owner: "Owner1,
                    rules: "Everyone for themselves.  May the best win."
                },
            },
```
Make sure to add to your template README what specs must be added for every game for an example.

### Step 3: create the template for each file
Place `gameInfo.js.hbs` inside of the `static` directory.  It is a typical handlebars file.

A Simple `gameInfo.js` may look like this:
```
export const {{specs.name}}GameInfo = {
    name: {{specs.name}},
    owner: {{specs.owner}},
    rules: {{specs.rules}}
}
```

# Dynamic Context
In addition to the [shared elements above](#shared-context-elements), a dynamic context contains these elements:
    * nodeTypes, dataTypes, and boilerPlateInfo, derived from the config
    * stackInfo: info about the stack (derived from the ns file)
    * childrenInfo: info about the children in a unit for a given component (again, derived from the ns file)

For instance, in this [sample config file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/config.yml) you can find a list of `dataFunctionTypes` that refer to an earlier list of `componentTypes`.  When an ns file (see the [sample ns file](https://github.com/YizYah/basicNsFrontTemplate/blob/master/sample.ns.yml)) for the template uses a dataFunctionType, `geenee` loads into contextForDynamic an object `boilerPlateInfo` that includes `componentType` for any given file.  

So your partials can refer to `boilerPlateInfo.componentType`.  For an example, see the next section ([Conditional Branching](#conditional-branching)).

As with all Handlebars helpers, you must explicitly specify their parameters and they do not have access to the full `geenee-rate` contextForDynamic.


# fileInfo
The `fileInfo` object contains two keys, useful for standard `geenee-rate` file identification when storing and retrieving custom code modifications.

* unitName: a name for a dynamic unit, or group of files. 
* component: the specific dynamic component or specific file.

This gets inserted at the beginning of a file as an `ns__file` comment for the sake of geenee-rate.  You normally don't have to do anything with it.