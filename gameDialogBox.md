Welcome to the GameDialogboxJs wiki!
### What is gameDialogBox ?
That method allows us to build a cool text animation within a box.

### How to use 
That method has 4 parameters

1.- message
2.- textColor
3.- deleteTime (is a boolean that can be set to true, but by default it is set to false)

deleteTime is use only if you want the box to disappear automatically.

If not set to true (a button) to close the dialogbox will be generated.

That button has an event handler with a giving function named .


```markdown
(###remove).
```

Do as follow :

```javascript
function remove(e){
document.body.removeChild(e.target.parentElement)
}

```


To see how to use that built-in function,  go to the example folder for a full understanding.


4.- opacity (optional)

##### Full Example :

With all of the 4 parameters

```javascript
var dialog = new gameDialogBox("Hello sir","black",true,0.7);
```

###### Example :
```javascript
var ph1 ="Hello i am gameBoxDialog library";

var dialog1 = new gameDialogBox(ph1,"black")

```

### Good to know :

You can place the dialogue box where ever you wish by using the built-in class >> .dialog-container in your css.

As follow : 

```css
.dialog-container{
margin-top:300px;
}

```
