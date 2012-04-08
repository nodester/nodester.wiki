**[[HOME|Home]]**&nbsp;·&nbsp; **[[CLI|CLI]]**&nbsp;&nbsp;·&nbsp;&nbsp;**[[REST|REST]]**&nbsp;&nbsp;·&nbsp;&nbsp;**[[INSTALL|Install-nodester]]**&nbsp;·&nbsp; [**FAQ**](http://nodester.com/help#faq)&nbsp;&nbsp;·&nbsp;&nbsp;**[[Common Problems|Common-problems]]**
<hr>


<hr />

   Our command line interface allows you to manage your user account and applications with simple commands. Before you can begin using
   these commands, you need to install the Nodester CLI using NPM.

## Installation

    npm install nodester-cli -g

<hr />
<table class="bordered-table zebra-striped">
   <tr>
      <td><b>coupon</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester coupon &lt;email address&gt;</td>
   </tr>
   <tr>
      <td><b>user</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester user create &lt;username&gt; &lt;password&gt; &lt;email address&gt; &lt;file containing ssh public key&gt; &lt;coupon code&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester user setup &lt;username&gt; &lt;password&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester user setkey &lt;file containing ssh public key&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester user setpass sendtoken</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester user setpass &lt;token&gt; &lt;new_password&gt;</td>
   </tr>
   <tr>
      <td><b>apps</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester apps list</td>
   </tr>
   <tr>
      <td><b>app</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester app create &lt;appname&gt; &lt;initial js file&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester app info &lt;appname&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester app logs &lt;appname&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester app start &lt;appname&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester app restart &lt;appname&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester app stop &lt;appname&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester app gitreset &lt;appname&gt;</td>
   </tr>
   <tr>
      <td><b>npm</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester npm list &lt;appname&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester npm install &lt;appname&gt; &lt;packages&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester npm update &lt;appname&gt; &lt;packages&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester npm uninstall &lt;appname&gt; &lt;packages&gt;</td>
   </tr>
   <tr>
      <td><b>env</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester env get &lt;appname&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester env set &lt;appname&gt; &lt;key&gt; &lt;value&gt;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester env delete &lt;appname&gt; &lt;key&gt;</td>
   </tr>
   <tr>
      <td><b>domain</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester domain</td>
   </tr>
   <tr>
      <td><b>status</b></td>
      <td>&nbsp;</td>
   </tr>
   <tr>
      <td>&nbsp;</td>
      <td>nodester status</td>
   </tr>
</table>
<p>
   If you would like to contribute to our open source Nodester CLI on <a href="https://github.com/nodester/nodester-cli">GitHub</a>, please send us pull requests :)
</p>
