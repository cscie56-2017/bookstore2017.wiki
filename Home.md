Welcome to the bookstore2017 wiki!

A note on proper set up for code from branches lecture9 and onward: as the project from that point onward includes in-line plugins, you will need to also clone those other projects into the parent directory of the bookstore2017 project:

https://github.com/cscie56-2017/shoppingcart2017

https://github.com/cscie56-2017/generateprice2017

The directory structure for the parents and children should look something like this

    bookstore 
    |__ bookstore
    |__ generateprice
    |__ shoppingcart

You will then also need to adjust the file paths found in bookstore/settings.gradle to point to the root of each of those projects on your machine