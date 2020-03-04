Welcome to the angular-datepicker2 wiki!

# How install
run `npm i angular-datepicker2`

# How use
First you need import `AngularDatepicker2Module` and set in imports in your app.module.ts
Then define `<angular-datepicker2></angular-datepicker2>` in template of your component. Thats all.

# Props
* shownDate : Date
* selectMode : [SelectMode](https://github.com/nsnayp13/angular-datepicker2/wiki/Interfaces)
* weekends : number[]
* selectedDates : Date[]
* weekStart : number
* viewMode : [ViewMode](https://github.com/nsnayp13/angular-datepicker2/wiki/Interfaces) | number
* vertical : boolean
* suggest : [Suggest](https://github.com/nsnayp13/angular-datepicker2/wiki/Interfaces)

# Events
* onDayClick : (event)