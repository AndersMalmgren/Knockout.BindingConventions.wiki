Any object of type _array_ including _observableArray_ can be bound to a select element.
```html
<select data-name="items"></select>
```
By convention it will look for a selectedItems (Multiselect) or selectedItem (Dropdown) member

```javascript
TestViewModel = function() {
    this.items = ["1", "2", "3"];
    this.selectedItem = ko.observable();
};
```
http://jsfiddle.net/MDHCK/5/

### Note
* companies > selectedCompany
* classes > selectedClass
* items > selectedItem

### Can select guard
By convention the lib will look for a **canChangeSelected**Item
```javascript
TestViewModel = function() {
    this.items = ["1", "2", "3"];
    this.selectedItem = ko.observable();
    this.canChangeSelectedItem = ko.observable(true);
};
```
http://jsfiddle.net/vRBGE/


### Options text and caption
Options caption and text can be bound using traditional data-binding. For text you can use this override.
```javascript
(function(ko) {
    var orgOptionsApply = ko.bindingConventions.conventionBinders.options.apply;
    ko.bindingConventions.conventionBinders.options.apply = function(name, element, bindings, options, type, data, viewModel) {
        orgOptionsApply.apply(this, arguments);
        
        if (options[0]["name"]) {
            bindings.optionsText = function() { return "name"; };
        }
    };
}(window.ko));
```
http://jsfiddle.net/tKdf7/1/