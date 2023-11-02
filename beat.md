### What is beat ?

The beat parameter is used to add flavor to the dialog message that simulate keyboards tonality.

this is the seventh parameter of the dialogbox, type of string .

### Different beat :

 1.-  sine    

2.- sawtooth

3.- square

4- triangle

#### Example :

```javascript
let message = new dialog.gameDialogBox(" hello world ,how are you doing today, i think the day is very awesome","red",false,"JcerelusDev",null,10,"sawtooth")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message2 = new dialog.gameDialogBox(" hello we are doing good ,how about you","red",false,"JcerelusDev",null,10,"triangle")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)
let message3 = new dialog.gameDialogBox(" hi, i am here too, nobody checks on me .","red",false,"JcerelusDev",null,10,"square")
.btnDialog.remove =(e)=>{
document.body.removeChild(e.target.parentElement)

let message4 = new dialog.gameDialogBox(" Bad very bad","red",true,"JcerelusDev",null,10,"sine")
}
  }

}
```

You can choose the one you feel comfortable with to adopt .