So, I've got a problem. For the past two years, with iNite trying its best to go completely digital, I've built several websites to bring our entire process online including an event website ([tjhsst.edu/inite](tjhsst.edu/inite)) and a Dashboard to allow acts to put in all of their information online themselves, eschewing the usual ritual of going through tens of Google Forms and manually changing information for each person ourselves ([tinyurl.com/initedash](tinyurl.com/initedash)).

But, next year, everyone on the leadership team will be new, except for Namaste's Webmaster, who, incidentally, doesn't know anything past Foundations Computer Science.

## Panic?

No.

## Design things to be modular

I tried three ways to do this:

## Try to teach everyone HTML

This failed spectacularly. I won't even talk about this any further. Never try to force a bio-kid into a computer lab.

## Try to make the website simple enough

Then, I tried to design the website in a way that anyone with a bit of HTML, PHP, and SQL knowledge could jump into it and change numbers around to get it to work. I added comments and tried to make things very clear.

For example:

    //Show Program prints here:
    if($i == 0){
         echo "<li class='active'><a id='program-nav-$i' class='waves-effect waves-light truncate' onclick='javascript:openProgram($i)'>".mysql_result($result,$i,"Name")."</a></li>";
    } elseif ($i == mysql_result($showVars, $showNum, "showinter")) { //INSERT INTERMISSION NUMBER HERE!!!!!
        echo "<li class='red'><a id='program-nav-inter' class='waves-effect waves-light white-text'>Intermission</a></li>";
        echo "<li><a id='program-nav-$i' class='waves-effect waves-light truncate' onclick='javascript:openProgram($i)'>".mysql_result($result,$i,"Name")."</a></li>";
    } else {
        echo "<li><a id='program-nav-$i' class='waves-effect waves-light truncate' onclick='javascript:openProgram($i)'>".mysql_result($result,$i,"Name")."</a></li>";
    }

But, the issue with this is that it's not only unclear what the user has to change, but also it's hard for someone to find it in the first place. And, especially with all the MySQL commands and PHP integration within the HTML, anyone lacking experience would get lost.

## Screw it and make a separate page and take everything with variables.

The easiest solution to this dilemma is to simply let your user remain unaware of what's going on. Ignorance is bliss. But, you have to take charge. So, I built a separate page and data table that simply stores all of the key variables for the show. On each iNite related webpage, I can call up that database and inject the data from the table, removing the need to edit the website's code at all. I store everything from the year of the show to the logo's path on the server. This makes the entire website system dynamic and easy to manipulate.

![iNite Variables Page Screenshot](http://i.imgur.com/XDVPwjP.png)

So, that section for the echoing the program for the show became this:

     if($i == 0){
          echo "<li class='active'><a id='program-nav-$i' class='waves-effect waves-light truncate' onclick='javascript:openProgram($i)'>".mysql_result($result,$i,"Name")."</a></li>";
     } elseif ($i == mysql_result($showVars, $showNum, "showinter")) {
          echo "<li class='red'><a id='program-nav-inter' class='waves-effect waves-light white-text'>Intermission</a></li>";
          echo "<li><a id='program-nav-$i' class='waves-effect waves-light truncate' onclick='javascript:openProgram($i)'>".mysql_result($result,$i,"Name")."</a></li>";
     } else {
          echo "<li><a id='program-nav-$i' class='waves-effect waves-light truncate' onclick='javascript:openProgram($i)'>".mysql_result($result,$i,"Name")."</a></li>";
     }

Doesn't this look cleaner?

The benefit of this is that all the user has to do is change the variables on the other page and everything else happens magically for them. It's easy!

Make the website as easy to use as possible so that no one has to keep changing (and breaking) it in the future.

Dhruv Gupta