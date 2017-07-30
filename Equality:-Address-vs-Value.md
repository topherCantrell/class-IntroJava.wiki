TODO Expound on the email discussion with Melissa

You totally understand what you need to know about "==".

My confusing terminology "memory footprint" means the chunk of memory the object occupies in memory. Suppose I create two separate Point object both with X=5 and Y=40. Let's pretend in memory these objects both occupy 16 bytes. If we compare the 16 bytes for each object we'll find they are identical, but they are at different addresses in memory.

As you say, the "==" only compares the addresses. It does not compare the 16 bytes.

This seems intuitive, but in C/C++ the "==" will compare the memory footprints -- the 16 bytes. Comparing address or value -- which do you prefer? Are the points the same? What does "same" mean -- address or value?

Before you answer, consider strings like "hello world". When you use "==" on strings you almost always mean "are the values the same". But Java always compares pointers. Java programmers often forget this and use "==" instead of ".equals()" on strings (much more on Strings later in the course). In JavaScript the "==" runs the bytes (like in C++).

The important thing here is that you understand the difference between "equal" addresses and "equal" memory content.