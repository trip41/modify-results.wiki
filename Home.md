# How to setup a sweet filter function debugging environment!

1. ### setup a js build environment in sublime:
 see instructions [here](http://www.wikihow.com/Create-a-Javascript-Console-in-Sublime-Text). This will let you use cmd + b to execute your js code within sublime. Note that you will need to use debug() instead of console.log(), and that when you copy your code back into kimono, debug() will cause the function to break.

2. ### setup a dummy response to test on

3. ### write your filter function
you can then write your function below this and execute within sublime.

4. ### copy your filter function to the advanced tab in Kimono

5. ### check the results by hitting the JSON endpoint
If it fails, you might be using debug() which is unsupported.