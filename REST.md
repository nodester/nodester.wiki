[[**HOME**|Home]]&nbsp;·&nbsp; [[**CLI**|CLI]]&nbsp;&nbsp;·&nbsp;&nbsp;[[**REST**|REST]]&nbsp;&nbsp;·&nbsp;&nbsp;[[**INSTALL**|Install-nodester]]&nbsp;·&nbsp; [**FAQ**](http://nodester.com/help#faq)&nbsp;&nbsp;·&nbsp;&nbsp;[[**Common Problems**|Common-problems]]
<hr>



   The force is strong with our REST API.

## Base URL:
    http://api.nodester.com</b>

<hr />
<table class="bordered-table zebra-striped">
   <tr>
      <td><b>coupon</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled success">POST</a></td>
      <td><b>/coupon</b> - Creates coupon request for early access (pass in email)<br />
         <code>curl -X POST -d "email=your_address@gmail.com" http://nodester.com/coupon</code>
      </td>
   </tr>
   <tr>
      <td><b>user</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled success">POST</a></td>
      <td><b>/user</b> - Creates user account (pass in user and password and email and id_rsa.pub string) <i>Ensure that all + in the ssh key are substituted for their %2B counter parts, else your key will break. Run this on your command line to copy your RSA string and swap out the plus signs: "cat ~/.ssh/id_rsa.pub | sed s/'+'/'%2B'/g | pbcopy"</i><br />
         <code>curl -X POST -d "coupon=mycoupon&user=testuser&password=123&email=chris@nodester.com&rsakey=ssh-rsa AAAAB3NzaC1yc..." http://nodester.com/user</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled">PUT</a></td>
      <td><b>/user</b> - Updates user account (pass in password and/or RSA key - "cat ~/.ssh/id_rsa.pub | sed s/'+'/'%2B'/g | pbcopy")<br />
         <code>curl -X PUT -u "testuser:123" -d "password=test" http://api.nodester.com/user</code><br />
         <code>curl -X PUT -u "testuser:123" -d "rsakey=1234567" http://api.nodester.com/user</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled danger">DELETE</a></td>
      <td><b>/user</b> - Deletes user account (requires basic auth)<br />
         <code>curl -X DELETE -u "testuser:123" http://api.nodester.com/user</code>
      </td>
   </tr>
   <tr>
      <td><b>apps</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled primary">GET</a></td>
      <td><b>/apps</b> - Returns a list of all apps created by a user account (requires basic auth)<br />
         <code>curl -X GET -u "testuser:123" http://nodester.com/apps</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled success">POST</a></td>
      <td><b>/apps/&lt;appname&gt;</b> - Creates nodejs app for hosting (requires basic auth and returns the port address required for use along with a git repo to push to)<br />
         <code>curl -X POST -u "testuser:123" -d "start=hello.js" http://api.nodester.com/apps/a</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled">PUT</a></td>
      <td><b>/apps/&lt;appname&gt;</b> - Updates starting app name (requires basic auth, appname, and starting page and returns the port address required for use along with a git repo to push to and running status of the app)<br />
         <code>curl -X PUT -u "testuser:123" -d "start=hello1.js" http://api.nodester.com/apps/a</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled">PUT</a></td>
      <td><b>/apps/&lt;appname&gt;</b> - Start and stop your hosted nodejs app (requires basic auth, appname, and running=true|false and returns the port address required for use along with a git repo to push to)<br />
         <code>curl -X PUT -u "testuser:123" -d "running=true" http://api.nodester.com/apps/a</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled danger">DELETE</a></td>
      <td><b>/apps/&lt;appname&gt; </b>- Deletes nodejs app (requires basic auth and appname)<br />
         <code>curl -X DELETE -u "testuser:123" http://api.nodester.com/apps/&lt;appname&gt;</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled primary">GET</a></td>
      <td><b>/apps/&lt;appname&gt;</b> - get nodejs app info (requires basic auth and appname)<br />
         <code>curl -X GET -u "testuser:123"  http://api.nodester.com/apps/&lt;appname&gt;</code>
      </td>
   </tr>
   <tr>
      <td><b>applogs</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled primary">GET</a></td>
      <td><b>/applogs/&lt;appname&gt;</b> - Gets nodejs app logs (requires basic auth and appname)<br />
         <code>curl -X GET -u "testuser:123"  http://api.nodester.com/applogs/&lt;appname&gt;</code>
      </td>
   </tr>
   <tr>
      <td><b>env</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled">PUT</a></td>
      <td><b>/env</b> - Create/update environment key/value pair (requires basic auth, appname, and environment key and value)<br />
         <code>curl -X PUT -u "testuser:123" -d "appname=a&key=color&value=blue" http://api.nodester.com/env</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled danger">DELETE</a></td>
      <td><b>/env/&lt;appname&gt;/&lt;key&gt;</b> - Deletes environment key/value pair (requires basic auth, appname, and environment key)<br />
         <code>curl -X DELETE -u "testuser:123" http://api.nodester.com/env/&lt;appname&gt;/&lt;key&gt;</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled primary">GET</a></td>
      <td><b>/env</b> - Gets environment info (requires basic auth, appname, and environment key)<br />
         <code>curl -X GET -u "testuser:123" http://api.nodester.com/env/&lt;appname&gt;</code>
      </td>
   </tr>
   <tr>
      <td><b>status</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled primary">GET</a></td>
      <td><b>/status</b> - Returns platform status and number of apps hosted and running<br />
         <code>curl -X GET http://nodester.com/status</code>
      </td>
   </tr>
   <tr>
      <td><b>npm</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled success">POST</a></td>
      <td><b>/npm</b> - Allows you to manage the NPM packages for an application.<br />
         <code>curl -X POST  -u "testuser:123" -d "appname=a&action=install&package=express" http://api.nodester.com/npm</code><br />
         <code>curl -X POST  -u "testuser:123" -d "appname=a&action=update&package=express" http://api.nodester.com/npm</code><br />
         <code>curl -X POST  -u "testuser:123" -d "appname=a&action=uninstall&package=express" http://api.nodester.com/npm</code>
      </td>
   </tr>
   <tr>
      <td><b>appdomains</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled success">POST</a></td>
      <td><b>/appdomains</b> - Creates app domain for hosting example.com (requires basic auth)<br />
         <code>curl -X POST -u "testuser:123" -d "appname=test&domain=example.com" http://api.nodester.com/appdomains</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled danger">DELETE</a></td>
      <td><b>/appdomains/&lt;appname&gt;/&lt;domain&gt;</b> - Deletes app domain for hosting example.com (requires basic auth)<br />
         <code>curl -X DELETE -u "testuser:123" http://api.nodester.com/appdomains/&lt;appname&gt;/&lt;domain&gt;</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled primary">GET</a></td>
      <td><b>/appdomains</b> - Gets list of your domains (requires basic auth)<br />
         <code>curl -X GET -u "testuser:123"  http://api.nodester.com/appdomains</code>
      </td>
   </tr>
   <tr>
      <td><b>reset_password</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled success">POST</a></td>
      <td><b>/reset_password</b> - Sends a e-mail with a token to reset your user password<br />
         <code>curl -X POST -d "user=your_username" http://nodester.com/reset_password</code>
      </td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled">PUT</a></td>
      <td><b>/reset_password/&lt;token&gt;</b> - Updates your password using the provided token<br />
         <code>curl -X PUT -d "password=your_new_password" http://nodester.com/reset_password/&lt;token&gt;</code>
      </td>
   </tr>
   <tr>
      <td><b>gitreset</b></td>
      <td>&nbsp;</td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td><a class="btn disabled danger">DELETE</a></td>
      <td><b>/gitreset/&lt;appname&gt;</b> - Resets your Nodester git repository and npm list (pass in appname)<br />
         <code>curl -X DELETE -u "testuser:123" http://api.nodester.com/gitreset/&lt;appname&gt;</code>
      </td>
   </tr>
</table>
