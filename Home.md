# Welcome to the Knockout.BindingConventions wiki!

Knockout.BindingConventions is a Convention Over Configuration library for KnockoutJS, many of the convention rules are borrowed from the excellent Caliburn.Micro framework for WPF.

### Built in conventions:
* [Text](https://github.com/AndersMalmgren/Knockout.BindingConventions/wiki/Text-convention)
* [Visible](https://github.com/AndersMalmgren/Knockout.BindingConventions/wiki/Visible-convention)
* [Button](https://github.com/AndersMalmgren/Knockout.BindingConventions/wiki/Button-convention)
* [Input](https://github.com/AndersMalmgren/Knockout.BindingConventions/wiki/Input-convention)
* [Options](https://github.com/AndersMalmgren/Knockout.BindingConventions/wiki/Options-convention)
* [Foreach](https://github.com/AndersMalmgren/Knockout.BindingConventions/wiki/Foreach-convention)
* [Template](https://github.com/AndersMalmgren/Knockout.BindingConventions/wiki/Template-convention)

### Adding own conventions
It is possible to add your own conventions to the library, a word of advice, its most likely this part of the SDK will be rewritten to be more flexible so your own conventions might break.

That said, just add your own convention by adding a function to _ko.bindingConventions.conventionBinders_
The problem is that you cant change the rules for exiting conventions so its a good chance they will starve youre rule so that it will never be applied, its this that I want to fix for next release.