All objects of type _function_ can be bound to a button element. 
```html
<button data-name="save">Save</button>
```
The convention will also look for a function guard member on the ViewModel which by convention is prefixed with _can_

```javascript
TestViewModel = function() {
    var self = this;
    this.save = function() {
        self.canSave(false);
    };
    this.canSave = ko.observable(true);    
};
```
http://jsfiddle.net/3Ajnj/

### Anchors
Anchor support is not built in to the library because enable and disabling of anchors are not supported by KO, here is a way of doing it
http://jsfiddle.net/xCfQC/4/