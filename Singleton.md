TODO Expound on the email discussion with Melissa


You found the answer about the constructor. The "static" methods in a class have full access to the "private" members. If the constructors are all private then only a static method in the class can create objects.

Say you only want one "DataBaseConnection" object to ever exist in your application. You want all the code in your application to share this one single (singleon) object instance. Instead of "newing" one, people should call your static method to get the one instance. You would put a long comment in the code explaining this, but people think they know better than you. Somebody will call the public constructor if you give one. If you make your constructor private, then coders MUST go through your static method.
