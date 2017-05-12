 # <img src="http://firmino.somee.com/static/img/printAndroidAddressApp.png" with="30" height="55"> Address Book App: A Mobile App sample developed with Apache Cordova
<table>
<tr>
<td>
  <img src="http://firmino.somee.com/static/img/printAndroidAddressApp.png" width="180" height="300">
</td>
<td>
  <img src="http://firmino.somee.com/static/img/printAndroidAddressApp2.png" width="180" height="300">
</td>
</tr>
</table>

<p align="justify"> <a href="http://cordova.apache.org/">Apache Cordova</a> is a mobile application development framework that allows you create a mobile app with few steps using only HTML, CSS and Java Script. I developed this App using  Jquery, AngularJS and Bootstrap, but you can use other Frameworks for web development.</P>
<p align="justify">Address Book App consumes a REST Web Api to create a new Contact, edit a Contact, delete a Contact and list all Contacts. This REST Web Api actually doesn't create, update or delete a record, but it returns a valid http status to simulate these operations. For data manipulation and presentation it uses Angular.js with bootstrap. It allow contains referente to Sweet Alert (customized popups).<br>
<i>Reference:</i><br>
Sweet alert: http://t4t5.github.io/sweetalert/<br>
Public API for test: https://jsonplaceholder.typicode.com/<p>

<h2>1 - Setting up your environment for Mobile development </h2>
1.1 - Install Node.JS.  How to: https://nodejs.org/en/ <br>
2.2 - Install the Apache Cordova with the npm. How to: https://cordova.apache.org/docs/en/latest/guide/cli/
<div><pre><code class="language-bash" data-lang="bash"><p>on OS X and Linux:</p>   <span class="nv">$ </span>sudo npm install -g cordova
</code></pre></div>
<div><pre><code class="language-bash" data-lang="bash"><p>on Windows:</p>   C:\&gt;npm install -g cordova
</code></pre></div>
<br>
<h2>2 - Create the App</h2>
2.1 - Go to the directory where you maintain your source code, and create a cordova project:
<div class="highlight"><pre><code class="language-bash" data-lang="bash"><span class="gp">$ </span>cordova create addressbookapp com.example.addressbookapp "Address Book App"
</code></pre></div>
2.2 - It will generate a directory structure like this:
 <img src="http://firmino.somee.com/static/img/dirapp.png" width="369" height="154"><br>
2.3 - Go to the folder "www" and delete all the files. <br>
2.4 - You should include at "www" folder the souce code(eg.: .html, .css and .js) of your app. Source code:https://github.com/danielfirmino/addressbookapp/tree/master/www
 <img src="http://firmino.somee.com/static/img/wwwfolder.png" width="250" height="233">
<br>
<h2>3- Add Platforms</h2>
<p>For this example,we will the Android platform, but it is possible build the app for other platforms like IOS. Lear more: at https://cordova.apache.org/docs/en/latest/guide/cli/ </p>
3.1 - Go to the app directory and run this command:
<div class="highlight"><pre><code class="language-bash" data-lang="bash"><span class="gp">$ </span>cordova platform add android
</code></pre></div>
<br>
<h2>4 - Build the App</h2>
4.1 Check the pre-requisites for building. How to:https://cordova.apache.org/docs/en/latest/guide/cli/
<div class="highlight"><pre><code class="language-bash" data-lang="bash"><span class="gp">$ </span>cordova requirements
</code></pre></div>
4.2 Build the app:
<div class="highlight"><pre><code class="language-bash" data-lang="bash"><span class="gp">$ </span>cordova build
</code></pre></div><br>
4.3 The "apk" android package will be created at:
..\addressbookapp\platforms\android\build\outputs\apk<br>
4.4 It's possible to install the ".apk" in your Android device to test it.





