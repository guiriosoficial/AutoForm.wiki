Custom methods allow you to create your own reusable value generators.
They are useful when the built-in generators do not provide the exact behavior you need.

# Global Methods
Custom methods are global.
This means that a custom method is not associated with a specific preset. Once created, it can be used by fields in any preset.
For example, you can create a method called randomUserId and use it across multiple presets.

# Cereating a custom method
To create a new method
1. Load any preset
2. In any field, open method selector
3. Scroll at the end of selector and cligh in `New Method +`
4. The editor will be open and now you can write your custom method
5. The save is automatic

# Editing custom method
You can edit by selecting you custom method at any field
1. Open field settings
2 Go to method tab
3. Edit you method

> **Tip:** By edint a method, evry fields that uses this method will be affected

# Editing custom method name
To edit a name of a custom method you need to
1. go to method editor
2. 4 You can edit method name by clicking in name above the editor
3. confirm you edition

Custom method names must be unique.

## Custom Method Rules
A custom method must be an arrow function.
For example:
```
() => "Hello"
```
Or:
```
(name) => `Hello, ${name}`
```
A method can receive one or more parameters:
```
(firstName, lastName) => `${firstName} ${lastName}`
```
Method always must to return something
```
(options) => {
  // Yout custom method
  return something
}
```

The returned value is used by AutoForm when filling the field.

## Using Other Generator
Custom methods can also access methods the other available generators.
This allows you to combine built-in generators with your own logic.
For example, a custom method can use a Faker generator and then transform its result:
```
() => faker.person.firstName().toUpperCase()
```
This makes custom methods useful for building more specialized generators from existing ones.
> See the generator documentation for the available methods and APIs
> - [Faker](https://fakerjs.dev/)
> - [Box4Dev](https://box4.dev/)


## Method Options
The same Options rules described in [Fields & Forms](https://github.com/guiriosoficial/AutoForm/wiki/Fields-&-Forms#options) apply to custom methods.

> **Tip:** Methods ar globals, but options works at field scope, so, you can pass diffrent options in diffrent filds to the same custom method


# Formatting custom method
Custom methods can be formatted using the built-in formatting action.
Formatting helps keep custom method code readable and consistently structured.
Is haves an auto format on close editor that can be turne of on [Configurations]()

# Deleting a custom method
Custom methods can be deleted from the Custom Methods editor.

**Be careful when deleting a method.**
Custocustom method may be referenced by fields in multiple presets. Removing the method also removes the method from any field that currently uses it.
Before deleting a method, make sure it is no longer needed by your presets.

