`auth.sessions` is responsible for maintaining a list of sessions and information regarding them. By default, `auth.sessions` is set to an instance of `SessionManager`.

The default `SessionManager` only uses in-memory storage, so shutting down the server will cause all data to be lost.

As with the other managers, `auth.sessions` may be set to a developer-provided object, though it is necessary that the new `auth.sessions` has the required functions (see table below). Extra functionality may be added with no affect to `express-cookie-session-auth`.

# Properties & Methods
☆ This method or property a requirement when providing your own implementation
<table style="width: 100%;">
    <thead>
        <tr>
            <th>Method/Property</th>
            <th>Returns/Type</th>
            <th>Description
    <tbody>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.model</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <pre>
{ 
    "userID": "string",☆
    "expires": 0,      ☆     //in ms
    ...
}
</pre>
                <hr/>
            </td>
            <td>
                Default model for <code>.new(...)</code>.<br/>
                <b>NOTE:</b> Internally, <code>model</code> will always have <code>.userID</code> and <code>.expires</code>. They will be added during <code>new()</code> and <code>set()</code> if not provided.
            </td>
        <tr>
            <td>
                <h4>
                    <pre><code>.purgeInterval</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>number</code>
                <hr/>
            </td>
            <td>Purge interval in ms for when sessions should be iterated through and deleted if expired.</td>
        </tr>
        <td>☆
            <h4>
                <pre><code>.maxAge</code></pre>
            </h4>
        </td>
        <td>
            <hr/>
            <code>number</code>
            <hr/>
        </td>
        <td>Maximum age in ms that a session can last.</td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.httpOnly</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>bool</code>
                <hr/>
            </td>
            <td>Specifies a session cookie's <a href="https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.6"><code>HttpOnly Set-Cookie attribute</code></a></td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.sameSite</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>bool</code>
                <ul>
                    <li><code>true</code> will set the <code>SameSite</code> attribute to <code>Strict</code> for strict same site enforcement.</li>
                    <li><code>false</code> will not set the <code>SameSite</code> attribute.</li>
                </ul>
                <hr/>
                <code>string</code>
                <ul>
                    <li><code>'lax'</code> will set the <code>SameSite</code> attribute to <code>Lax</code> for lax same site enforcement.</li>
                    <li><code>'none'</code> will set the <code>SameSite</code> attribute to <code>None</code> for an explicit cross-site cookie.</li>
                    <li><code>'strict'</code> will set the <code>SameSite</code> attribute to <code>Strict</code> for strict same site enforcement.</li>
                </ul>
                <hr/>
            </td>
            <td>
                Specifies the boolean or string to be the value for the <a href="https://datatracker.ietf.org/doc/html/draft-ietf-httpbis-rfc6265bis-03#section-4.1.2.7"><code>SameSite Set-Cookie attribute</code></a><br/>
            </td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.secure</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>bool</code>
                <hr/>
            </td>
            <td>Specifies a session cookie's <a href="https://datatracker.ietf.org/doc/html/rfc6265#section-5.2.5"><code>Secure Set-Cookie attribute</code></a></td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>
.new(userID, 
     model=this.model,
     maxAge=this.maxAge)
</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>string sessionID</code> if the new session was created.<br/>
                <hr/>
            </td>
            <td>
                Creates a new user session.<br/>
                Regardless of <code>model</code>, <code>model.userID = userID</code> and <code>model.expires = Date.now() + maxAge</code>.<br/>
                <b>NOTE:</b> There is no validation of <code>userID</code>: adding an ID not in <code>auth.users</code> will still work.
            </td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.get(id)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>model</code> of the session with the provided <code>id</code>.<br/>
                <hr>
                <code>undefined</code> if the session does not exist.<br/>
                <hr/>
                <code>false</code> if the session was unable to be retrieved (other).
                <hr/>
            </td>
            <td>
                Retrieves a session.<br/>
                <b>NOTE:</b> This function must always return an object with an <code>userID</code> and <code>expires</code>. 
            </td>
            <td>Retrieves a session.</td>
        </tr>
        <tr>
            <td>
                <h4>
                    <pre><code>.all()</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>[string]</code>
                <hr/>
            </td>
            <td>Retrieves a list of all session <code>id</code>s.</td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.set(id, model)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>true</code> if the session was successfully updated.<br/>
                <hr>
                <code>undefined</code> if the session does not exist.<br/>
                <hr/>
                <code>false</code> if the session was unable to be updated (other).
                <hr/>
            </td>
            <td>
                Updates a session's <code>model</code>.<br/>
                <b>NOTE:</b> While the model's <code>expires</code> can be updated using this method, it must be defined as a <code>Date</code>.<br/>
                <b>NOTE:</b> While the model's <code>userID</code> can be updated using this method, it must be defined as a string.<br/>
            </td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.del(id)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>true</code> if the session was deleted.<br/>
                <hr/>
                <code>undefined</code> if the session was not deleted because it did not exist.<br/>
                <hr/>
                <code>false</code> if the session was not deleted (other).<br/>
                <hr/>
            </td>
            <td>Deletes a session.</td>
        </tr>
        <tr>
            <td>
                <h4>
                    <pre><code>.purge()</code></pre>
                </h4>
            </td>
            <td>-</td>
            <td>Deletes all expired sessions.</td>
        </tr>
        <tr>
            <td>
                <h4>
                    <pre><code>.startPeriodicPurging()</code></pre>
                </h4>
            </td>
            <td>-</td>
            <td>
                Starts periodically purging expired sessions based on <code>.purgeInterval</code>.<br\>
                Called automatically on startup.
            </td>
        </tr>
        <tr>
            <td>
                <h4>
                    <pre><code>.stopPeriodicPurging()</code></pre>
                </h4>
            </td>
            <td>-</td>
            <td>Stops periodically purging expired sessions</td>
        </tr>
    </tbody>
</table>