`auth.logout` utilizes `auth.sessions` to clear the client's cookie and user session token.

`auth.logout(req, res)` provides a function to log a user out and delete the session token.

`auth.logout.endpoint` provides a function with the signature `function(req, res)` that can be used to easily create a logout endpoint.

# Method
<b>`auth.logout(req, res)`</b>

<b>NOTE:</b> As this method clears a cookie, it is imperative that it be called before any body is sent otherwise an error will be encountered stating<code>Error: Can't render headers after they are sent to the client.</code>.

## Return Values

<table>
<tr>
    <td><code>undefined</code></td>
    <td>Cookie not found</td>
</tr>
<tr>
    <td><code>false</code></td>
    <td>Corresponding session token not found (session may have expired)</td>
</tr>
<tr>
    <td><code>true</code></td>
    <td>Logout successful</td>
</tr>
</table>

<b>NOTE:</b> `req.session`/`.user`/`.groups` is updated upon successful logout.

# Endpoint
`auth.logout.endpoint` provides an optional ready-to-use endpoint for logging users out.

## Example
<pre><code>

const express = require('express');
const app = express();

app.use(express.json()); //Needed

const cookieParser = require('cookie-parser');
app.use(cookieParser("secret"));

const auth = require('express-cookie-session-auth');
app.use(auth);

app.post("/logout", auth.logout.endpoint);
</code></pre>

## Response codes
<table>
<tr>
    <td><code>200</code></td>
    <td>Logout successful</td>
</tr>
<tr>
    <td><code>406</code></td>
    <td>Not logged in</td>
</tr>
<tr>
    <td><code>409</code></td>
    <td>Conflict with server state (session may have expired)</td>
</tr>
</table>