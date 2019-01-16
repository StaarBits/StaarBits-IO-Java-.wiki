# StaarBits IO Wiki
This project is based on a way to do I/O (input & output) uses.
* HTTP <br>
We have gotten a base API for Http, this base API allows you to execute METHODS simply calling a 
constructor and a method. For example, you're needing to execute a `"GET"` method within a timeout
of 5 seconds. You will use: <p><code>`new com.staarbits.io.http.GetHttpMethodExecutor(5000, 
"address").execute();`</code> <br>
And do not forget to use a try-catch for HttpRequestFailException or simply makes your method
throw it.<br>
* YAML <br>
Our IO library (from the package "com.staarbits.io.yaml.*") also contains a YAML representation which is 
the same of the Bukkit, you may find on their page on <code><a href="https://github.com/bukkit/bukkit">
GitHub</a></code>.
* JSON <br>
Our IO library (from the package "com.staarbits.io.json.*") also contains a JSON representation which is
the same that Asomov written, you may find on his page on <code><a href=https://github.com/asomov/Simple-JSON/>
GitHub</code>.