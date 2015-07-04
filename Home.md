## Page Slider

Page slider is a modular custom control built in angular! Helps web developers to quickly insert a pagination control if the results are stored away in JS array. Page slider is lightweight and does not make an array of pagination nav-pills for each page number. Instead uses the prev/ next page to get to the desired page. 

## To make it work

* Parent scope ( controller or directive ) should have result set. 
* Parent scope should implement logic for changing the page. Page slider makes no assumptions on what is displaying piece in the html. table / list , Page slider only notifies of the page movement and the index of the page to which it has to move to.

### Pages in an array
To best put it - it is an array that holds indices of the pages to be displayed. 

`totalpages =[1,2,3,,4,5,6,7...]`


`<page-slider`
`totalpages="totalpages"`
`></page-slider>`

this can serve as a bit of misnomer but the idea here is to remember that totalpages is not the count of pages to be managed by the page slider. :confused: sometime in the upcoming versions I might as well consider renaming this.

### Current page
Specifying the current page would involve just setting the ``currentpage`` attribute for the directive from the parent controller. 

`<page-slider`
`currentpage="currentpage"`
`></page-slider>`


### Moving pages
Emitting calls to the parent, would be for the page slider to let the parent scope know to move to the next splice of data.Getting the next splice of the data is ofcourse not the responsibility of the page slider, but emitting the calls certainly is. The page slider directive emits the calls and splicing is then take up by the controller and the filter together


and here is how the directive gets plugged with the controller in the HTML

`<page-slider totalpages="totalpages"`
                     `currentpage="currpage"`
                     `gotopage="gotopage()"></page-slider>`