By using `app.use(express-cookie-session-auth)`, <a href="https://expressjs.com/en/api.html#req">`express.Request`</a> will be populated with information on the current session.

# Properties & Methods
<table style="width: 100%;">
    <thead>
        <tr>
            <th>Method/Property</th>
            <th>Returns</th>
            <th>Description
    <tbody>
        <tr>
            <td>
                <h4>
                    <pre><code>.user</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>null</code> if there is no user session.
                <hr/>
                <pre>
{ 
    "id": "string",
    "password": "string",
    ...
}
</pre>
                <hr/>
            </td>
            <td>
                Gets the current user model.<br/>
                <b>Note:</b> This is a <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get">getter</a> that calls <code>auth.users.get(req.session.userID)</code>
            </td>
        </tr>
        <td>
            <h4>
                <pre><code>.groups</code></pre>
            </h4>
        </td>
        <td>
            <hr/>
            <code>null</code> if there is no user session.
            <hr/>
            <pre>
["string"]
</pre>
            <hr/>
        </td>
        <td>
            Gets the current user's groups.<br/>
            <b>Note:</b> This is a <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get">getter</a> that calls <code>auth.groups.with(req.session.userID)</code>
        </td>
        </tr>
        <tr>
            <td>
                <h4>
                    <pre><code>.session</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>undefined</code> if there is no client-side user session cookie.
                <hr/>
                <code>null</code> if there is a client-side user session cookie, but no matching session server-side (e.g. expired session).
                <hr/>
                <pre>
{ 
    "id": "string",
    "userID": "string",
    ...
}
</pre>
                <hr/>
            </td>
            <td>
                The current session's model.
            </td>
        </tr>
        <tr>
            <td>
                <h4>
                    <pre><code>.loggedIn</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>req.session</code>
                <hr/>
            </td>
            <td>
                Tells if the user is logged in or not.<br/>
                <b>Note:</b> This is a <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/get">getter</a> that returns <code>req.session</code>
            </td>
        </tr>
    </tbody>
</table>