`auth.login` utilizes `auth.users` and `auth.sessions` to create a cookie and a session token, which together are used to manage session.

`auth.login(req, res, username, password)` provides a function to log a user in and create a session token.

`auth.login.endpoint` provides a function with the signature `function(req, res)` that can be used to easily create a login endpoint.

# Method
<b>`auth.login(req, res, username, password)`</b>

<b>NOTE:</b> As this method sets a cookie, it is imperative that it be called before any body is sent otherwise an error will be encountered stating<code>Error: Can't render headers after they are sent to the client.</code>.

## Return Values

<table>
<tr>
    <td><code>undefined</code></td>
    <td>User not found</td>
</tr>
<tr>
    <td><code>false</code></td>
    <td>Password mismatch</td>
</tr>
<tr>
    <td><code>true</code></td>
    <td>Login successful</td>
</tr>
</table>

<b>NOTE:</b> `req.session`/`.user`/`.groups` is updated upon successful login.

# Endpoint
`auth.login.endpoint` provides an optional ready-to-use endpoint for logging users in. As some functionality may want to be expanded

`auth.login.endpoint` requires that `req.body` be defined with `req.body.username` and `req.body.password` as strings. This can be accomplished using `express.json()`. Various response codes are given depending on if the login was successful or not.

## Example
<pre><code>

const express = require('express');
const app = express();

app.use(express.json()); //Needed

const cookieParser = require('cookie-parser');
app.use(cookieParser("secret"));

const auth = require('express-auth');
app.use(auth);

app.post("/login", auth.login.endpoint);
</code></pre>

## Expected Body
<pre><code>
{
    "username": "string",
    "password": "string
}
</code></pre>

## Response codes
<table>
<tr>
    <td><code>200</code></td>
    <td>Login successful</td>
</tr>
<tr>
    <td><code>401</code></td>
    <td>Login failed</td>
</tr>
</table>