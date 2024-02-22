Welcome to the GameDialogboxJs wiki!
### What is gameDialogBox ?
That method allows us to build a cool text animation within a box.

### Version :

There are two versions for that library : 

1.- cdn version

2.- es6 module version

When using the import version
```javascript
import dialog from "./gamedialogbox.min.js"
```

Make sure you have the library locally by cloning the repo or downloading the gamedialogbox.min.js raw file here in github

### How to use 
That function has 7 parameters

1.- message

2.- textColor

3.- deleteTime (is a boolean that can be set to true, but by default it is set to false)

deleteTime is use only if you want the box to disappear automatically.

If not set to true (a button) to close the dialogbox will be generated.



That button has an event handler with a giving method named
(btnDialog.remove) that attach to every dialogbox.


Do as follow :

```javascript
let message = new dialog.gameDialogBox(" hello world ,how are you doing today, i think the day is very awesome","red",false,"JcerelusDev",0.5,60,"sine")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
}

```

##### Important :

If deleteTime not set to true, you don't have to use the above method : 




4.-Speakername : Is used to display the name of the one who is speaking in the dialogue box
. If not specified The system name will be display as Dialog_Box.

To see how to use that built-in function,  go to the example folder for a full understanding.


5.- opacity (optional)
  
6.- textSpeed(optional) takes care of the speed of the text either slow or fast, it's all on you.
low value fast and high value slow .

7.- beat 

 <a href="https://github.com/JcerelusDev/GameDialogboxJs/wiki/beat">Learn about beat</a>

####Important 
If you don't need opacity and you want to use textSpeed set opacity to null.
textSpeed can take value from 0 to 60.



##### Full Example :

With all of the 6 parameters

```javascript
var dialog = new dialog.gameDialogBox("Hello sir","black",true,"Spiderman",0.7,20,"triangle");
```
Or without opacity

```javascript
var dialog = new dialog.gameDialogBox("Hello sir","black",true,"Spiderman",1,20,"sine");
```



### Example with the cdn version :

```javascript
let message = new gameDialogBox(" hello world ,how are you doing today, i think the day is very awesome","red",false,"JcerelusDev",0.5,60,"sine")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message2 = new gameDialogBox(" hello","red",false,"JcerelusDev",0.5,60,"sine")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message3 = new gameDialogBox(" hi","red",true,"JcerelusDev",0.5,60,"sine")
}
}
```

### Example with es6 module

```javascript
import dialog from "./gamedialogbox.min.js"

let message = new dialog.gameDialogBox(" hello world ,how are you doing today, i think the day is very awesome","red",false,"JcerelusDev,0.5,60,"sine"")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message2 = new dialog.gameDialogBox(" hello","red",false,"JcerelusDev",1,60,"sine")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message3 = new dialog.gameDialogBox(" hi","red",true,"JcerelusDev",0.5,60,"sine")
}
}

```

if you don't want to use deleteTime set it to false as shown above and the button will be added

###### Example :
```javascript
var ph1 ="Hello i am gamedialogbox library";

let message1 = new gameDialogBox(ph1,"black",false,"Mr Bot",0.5,60,"sine")


```

### Good to know :

You can place the dialog box where ever you wish by using the built-in class >> .dialog-container in your css.

As follow : 

```css
.dialog-container{
margin-top:300px;
}

```

### How to use the remove method ?

```javascript
let message = new gameDialogBox(" hello world ,how are you doing today, i think the day is very awesome","red",false,"JcerelusDev",0.5,60,"sine")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message2 = new gameDialogBox(" hello","red",false,"JcerelusDev",0.5,60,"sine")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message3 = new gameDialogBox(" hi","red",true,"JcerelusDev",0.5,60,"sine")
}
}



```

As you can notice the remove method is attach to every dialogbox button when deleteTime is set to false