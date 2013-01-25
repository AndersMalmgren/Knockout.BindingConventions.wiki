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
http://jsfiddle.net/MDHCK/

### Note
* companies > selectedCompany
* classes > selectedClass
* items > selectedItem


### Options text
Options text can be bound using traditional data-binding