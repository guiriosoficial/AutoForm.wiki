Custocustom method may be referenced by fields in multiple presets. Removing the method also removes the method from any field that currently uses it.
Before deleting a method, make sure it is no longer needed by your presets.

# Theme
Controls the visual theme of the application.

You can choose between Light, Dark or, System, that gets you System configurations.
choose the theme that best fits your environment.

# Import Strategy
Import strategies define how AutoForm handles conflicts when importing presets.
This is particularly relevant when the imported data contains presets or custom methods that already exist in the current installation.
The strategy determines what AutoForm should do when an imported item conflicts with an existing item.
Configure the strategy before importing presets if you want imports to follow a consistent behavior.
You can Choose between
- Appen
- Overwrite
- Replace all
- Always ask

## Append
It will import just none duplicated presets and keep your current presets

## Overwrite
It will overrite duplicated presets, by deleting your existent duplicated presets and import incoming duplicated presets

## Replace all
It will remove all yout presets and import all incoming presets

## Always ask
Always that a conflict is detected, will ask the strategy you want to apply

> Import strategies are also referenced in the [Presets](https://github.com/guiriosoficial/AutoForm/wiki/Presets#import-strategies) documentation.

# Application Language
The Language setting controls the language used by the AutoForm interface.
This setting only affects the application UI.
It does not determine the language or locale used to generate data.

# Methods Locale
The Locale setting controls the locale used by Faker when generating values.
For example, changing the Faker locale can affect generated names, addresses, phone numbers, and other localized data.
This setting is independent from the application's interface language.

# Hidden Catalogs
The Hidden Catalogs setting allows you to remove specific method catalogs from the method listing.
This is useful when you do not use certain generators and want to keep the method selector cleaner.
For example, if you only use Faker and custom methods, you can hide other catalogs from the list.
Hiding a catalog does not delete its methods or affect existing fields that use them.
It only removes the catalog from the visible method listing.

# Auto Format Custom Methods
You can switch this to enable or disable autoformat on custom method editor