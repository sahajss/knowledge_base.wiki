I had trouble for a day with a simple css problem in my code. It had to deal with the centering of buttons. Normally, I thought that having a wrapper div encapsulating the buttons and then centering the div would be enough. However, the code wouldn't work. It looked like this initially: 
``.wrapper{
    margin-left: auto ;
    margin-right: auto ;
}
.logindiv{
    float: right;
}
.signupdiv{
    float: right;
}
``
I attempted to use the margin-left and margin-right commands to try to center the block. Upon researching, I found out that the CSS margin properties primarily set the size of a white space outside borders. This tool, while useful in some cases, wasn't ideal for my specific situation of centering. Hence, my search resumed and I came across the inline-block property. While using the float element is more universal to create a grid of blocks or bosses to fill the browser width and wrap snugly, the inline-block element makes this job even easier. Inline blocks are essentially inline elements but can have a set width and set height. This makes it easier for the elements to be cleanly aligned together. 

My final code looked like this:

``
.wrapper{
    width: 100%;
    text-align: center;
}
.logindiv{
    display: inline-block;
}
.signupdiv{
    display: inline-block;
}
.IN{
	position: center;
}
``