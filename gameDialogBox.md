Welcome to the GameDialogboxJs wiki!
### What is gameDialogBox ?
That method allows us to build a cool text animation within a box.

### How to use 
That method has 6 parameters

1.- message

2.- textColor

3.- deleteTime (is a boolean that can be set to true, but by default it is set to false)

deleteTime is use only if you want the box to disappear automatically.

If not set to true (a button) to close the dialogbox will be generated.



That button has an event handler with a giving function named
(remove).


Do as follow :

```javascript
function remove(e){
document.body.removeChild(e.target.parentElement)
}

```

##### Important :

If deleteTime not set to true, you don't have to use the following inside of the remove function : 

```javascript
function remove(e){
document.body.removeChild(e.target.parentElement)
}
```


4.-Speakername : Is used to display the name of the one who is speaking in the dialogue box
. If not specified The system name will be display as Dialogue_Box.

To see how to use that built-in function,  go to the example folder for a full understanding.


5.- opacity (optional)
  
6.- textSpeed(optional) takes of the speed of the text either slow or fast, it's all on you.
low value fast and high value slow .

####Important 
If you don't need opacity and you want to use textSpeed set opacity to null.
textSpeed can take value from 0 to 60.



##### Full Example :

With all of the 6 parameters

```javascript
var dialog = new gameDialogBox("Hello sir","black",true,"Spiderman",0.7,20);
```
Or without opacity

```javascript
var dialog = new gameDialogBox("Hello sir","black",true,"Spiderman",false,20);
```



###### Example :
```javascript
var ph1 ="Hello i am gameBoxDialog library";

var dialog1 = new gameDialogBox(ph1,"black",true)

```
if you don't want to use deleteTime set it to false

###### Example :
```javascript
var ph1 ="Hello i am gameBoxDialog library";

var dialog1 = new gameDialogBox(ph1,"black",false,"Mr Bot")


```

### Good to know :

You can place the dialogue box where ever you wish by using the built-in class >> .dialog-container in your css.

As follow : 

```css
.dialog-container{
margin-top:300px;
}

```

### How to use the remove function ?

```javascript
let mess =`
Hello sir, i hope you are not
doing very well.`

let mess2 =`
Hello sir, You are not kind.`

let mess3 =`
Hello Shortest guys, stop fighting.`

let mess4=`
Hey leave us alone`


var ph = new gameDialogBox(mess,"black",false,"Zelda")



var textCount = 0

function remove(e){
textCount++

if(textCount == 1){
document.body.removeChild(e.currentTarget.parentElement)
var ph2 = new gameDialogBox(mess2,"gold",false,"Pokemon")


}


if(textCount == 2){
document.body.removeChild(e.currentTarget.parentElement)
var ph3 = new gameDialogBox(mess3,"white",true,"Spiderman")


setTimeout(function(){
var ph4 = new gameDialogBox(mess4,"red",true)
},6000)

}




}
```
