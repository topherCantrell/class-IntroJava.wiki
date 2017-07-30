TODO Expound from the email discussion with Melissa


You found the answer about the constructor. The "static" methods in a class have full access to the "private" members. If the constructors are all private then only a static method in the class can create objects.

Say you only want one "DataBaseConnection" object to ever exist in your application. You want all the code in your application to share this one single (singleon) object instance. Instead of "newing" one, people should call your static method to get the one instance. You would put a long comment in the code explaining this, but people think they know better than you. Somebody will call the public constructor if you give one. If you make your constructor private, then coders MUST go through your static method.

You totally understand what you need to know about "==".

My confusing terminology "memory footprint" means the chunk of memory the object occupies in memory. Suppose I create two separate Point object both with X=5 and Y=40. Let's pretend in memory these objects both occupy 16 bytes. If we compare the 16 bytes for each object we'll find they are identical, but they are at different addresses in memory.

As you say, the "==" only compares the addresses. It does not compare the 16 bytes.

This seems intuitive, but in C/C++ the "==" will compare the memory footprints -- the 16 bytes. Comparing address or value -- which do you prefer? Are the points the same? What does "same" mean -- address or value?

Before you answer, consider strings like "hello world". When you use "==" on strings you almost always mean "are the values the same". But Java always compares pointers. Java programmers often forget this and use "==" instead of ".equals()" on strings (much more on Strings later in the course). In JavaScript the "==" runs the bytes (like in C++).

The important thing here is that you understand the difference between "equal" addresses and "equal" memory content.