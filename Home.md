# SEATS IO GENERAL INFO
## DESIGN YOUR FLOOR PLAN
First things first: you need to create a floor plan. To make this easy, we developed an in-browser designer tool, allowing you to just point and click, drag and drop the elements on your floor plan.
You can try it out for yourself using the [online demo](http://www.seats.io/demos/designer).

![image1](http://www.seats.io/public/img/docs/designer.png)

## RENDER THE FLOOR PLAN
Once you have your floor plan, it’s time to start showing it to your users. Here is how it works:
First, you need to create an event for your floor plan. In seats.io speak, an event is a single instance of a concert, show or sports match. An event is used to keep track of which seat is booked or free; this allows you to re-use the same floor plan for multiple events, without having to go over the design process again.
You can create events for floor plans through the seats.io dashboard, or through the API.
Then, you’ll need to edit the html of the page in which you want to show the seating chart, and do this: add a <div> in which seats.io will render the floor plan, include chart.js, and finally configure and render the floor plan in javascript.

# ABOUT THIS API
## WHAT DOES IT DO?
The API will (hopefully) make integration into the seats.io seatplan api more easy. 

You need an account with seats.io to be able to operate this API. 
The account will give you 3 keys.
A public, secret and designer key. With these keys you are able to operate this API.

You mostly will require only a couple lines of code to start working with this API.

     // Get the seatplans from the service 
            SeatsIo.ChartService seatplanService = new SeatsIo.ChartService();
            var seatPlans = seatplanService.List(secretKey);

This part of code return a list of all seatplans you have created under the secretkey.

# LICENSE
MIT License

Copyright (c) 2016 Frank de Pijper, WIM4you Services

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.