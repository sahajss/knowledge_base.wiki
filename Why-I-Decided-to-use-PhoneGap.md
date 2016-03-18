##The Problem

I started my application on Android Studio, the same way I would with any other Android app, and it went well at first. My application chiefly revolves around downloading and sorting through stock data from an API. The file came in .csv format, and provided a host of information about each stock input, including historical market closing prices, highs, lows, volume, dividend, and adjusted prices. Since my stock only needed historical price data, I would only need information provided by a few of the columns in the given file, but the only simply way to do that was by downloading the file as a string and sorting through each column based on the character indexes that held the stock prices.  

##The Dilemma

Recently, I lost most of the code for my application after accidentally deleting the user account that contained my Android Studio files off my computer. As I was rebuilding my application, I learned about a program named PhoneGap that allowed the user to code mobile applications with HTML. I had the option of either creating my application through XML again or using HTML instead this time.

##The Solution

Knowing that I would have to sort through a .csv file, I decided to use PhoneGap and program my application using HTML instead. JQuery makes downloading .csv files much easier, and returns the .csv or .txt file sorted by commas, which in turn makes it simple to create a table in html and input all of my stock data into the table. 


      $(document).ready(function(){
         $("button").click(function(){
             $("p").hide();
               $.ajax({
                 type: "GET",
                 url: "https://www.quandl.com/api/v3/datasets/WIKI/" + symbol + ".csv",
                 dataType: "text",
                 success: function(data) {processData(data);}
               });
         });
     });
     function processData(allText) {
       var allTextLines = allText.split(/\r\n|\n/);
       var headers = allTextLines[0].split(',');
       var lines = [];
   
       for (var i=1; i<allTextLines.length; i++) {
           var data = allTextLines[i].split(',');
           if (data.length == headers.length) {
   
               var tarr = [];
               for (var j=0; j<headers.length; j++) {
                   tarr.push(headers[j]+":"+data[j]);
               }
               lines.push(tarr);
           }
       }
       // alert(lines);
     }

I'm still experimenting with parsing through data in html tables, but it's much more efficient than using a single string that was returned using asynctask in Android Studio.

The application runs much more quickly now that the program doesn't need to traverse through an entire string looking for specific character indexes, but just down a single column or two at the time. I'd recommend using PhoneGap to anybody who needs to work with files that may be too large or take too long to handle with the limited tools in Android Studio. Good luck, and have fun!