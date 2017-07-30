Welcome to the class-IntroJava wiki!

I'll add supplemental material and frequently asked questions here. 

You can search this wiki and repo with the "search" field at the top. Scroll through the FAQ question below. Scroll through the list of wiki pages in the sidebar on the right.

## Shouldn't a class have at least one public constructor?

Remember that the static methods of a class can call the private constructors. There are times you'll want to force the users of your code to go through a static method to get an object instead of just creating their own object manually.

See the wiki page on the [Singleton Design Pattern](https://github.com/topherCantrell/class-IntroJava/wiki/Singleton).