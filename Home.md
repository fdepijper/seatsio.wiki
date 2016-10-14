## DESIGN YOUR FLOOR PLAN
First things first: you need to create a floor plan. To make this easy, we developed an in-browser designer tool, allowing you to just point and click, drag and drop the elements on your floor plan.
You can try it out for yourself using the [online demo](http://www.seats.io/demos/designer).

![image1](http://www.seats.io/public/img/docs/designer.png)

## RENDER THE FLOOR PLAN
Once you have your floor plan, it’s time to start showing it to your users. Here is how it works:
First, you need to create an event for your floor plan. In seats.io speak, an event is a single instance of a concert, show or sports match. An event is used to keep track of which seat is booked or free; this allows you to re-use the same floor plan for multiple events, without having to go over the design process again.
You can create events for floor plans through the seats.io dashboard, or through the API.
Then, you’ll need to edit the html of the page in which you want to show the seating chart, and do this: add a <div> in which seats.io will render the floor plan, include chart.js, and finally configure and render the floor plan in javascript.