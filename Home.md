Welcome to the class-IntroJava wiki!

I'll add supplemental material and frequently asked questions here. 

You can search this wiki and repo with the "search" field at the top. Scroll through the FAQ question below. Scroll through the list of wiki pages in the sidebar on the right.

## How do I use the UAH Canvas portal?

[Using the UAH Course Site](https://github.com/topherCantrell/class-IntroJava/wiki/Using-the-UAH-Course-Site)

## Shouldn't a class have at least one public constructor?

Remember that the static methods of a class can call the private constructors. There are times you'll want to force the users of your code to go through a static method to get an object instead of just creating their own object manually.

See the wiki page on the [Singleton Design Pattern](https://github.com/topherCantrell/class-IntroJava/wiki/Singleton).

## What's with the resource leak warning in "getInteger()"?

We will learn all about Input and Output Streams later in the course, but here is answer.

Eclipse knows that when you "new Scanner" then later you should call "close()" on the object when you are done with it. (It knows this because Scanner implements "Closeable" -- more later in the course.)

The best practice is to "new Scanner" near the top of main and then "close()" it on the way out of main. Then you don't even need a separate "getInteger" function at all. You just call "in.nextInt()" when you need an integer right there in main. The way I have it keeps the code as simple as possible, but the warning does nag on me as it does you! I treat warnings like errors and get them all out of my code!

Eclipse will offer to add a "@SuppressWarning" annotation to ignore the warning. We'll talk about annotations later too! You essentially tell Eclipse "Yes, I know I'm not closing this stream ... but this is System.in, which is a special stream that doesn't need closing. Trust me."

