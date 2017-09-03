Welcome to the TestChat wiki!

# TestChat
first commit - created with chat sdk (https://chatsdk.co/docs/android-quickstart/)

setup:

-create firebase account
-create a new project and add two apps, 
-generate google-services json with firebase account and add to firebase_plugin and app module
-change these lines in ~\sdk\src\main\java\com\braunster\chatsdk\network\BDefines.java
    
    public static final String BRootPath = "testRoot/";
    public static String ServerUrl = "https:/"your_application.firebaseio.com/" + BRootPath;
    public static String FirebaseStoragePath = "gs://"your_application".appspot.com";

-To be continued


The MIT License (MIT)
Copyright (c) <2016> <Chat SDK>
Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
