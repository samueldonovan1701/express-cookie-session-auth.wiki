
`auth.users` is responsible for maintaining a list of users and information regarding them. By default, `auth.users` is set to an instance of `UserManger`.

The default `UserManager` only uses in-memory storage, so shutting down the server will cause all data to be lost. It is intended for testing and rapid development. 

As with the other managers, `auth.users` may be set to a developer-provided object, though it is necessary that the new `auth.users` has the same functions available as the default `UserManager`, and that returned values are of the same type. Extra functionality may be added with no affect to `express-cookie-session-auth`.


**NOTE:** While it is not necessary that custom user models be supported by a developer provided user manager, it is imperative that the `get` function returns an object with an `id` and `password`. 


# Properties & Methods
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
    "id": "string", ☆
    "password": "string", ☆
    ...
}
</pre>
                <hr/>
            </td>
            <td>
                Default model for <code>.add(...)</code>.<br/>
                <b>NOTE:</b> Internally, <code>model</code> will always have <code>.id</code> and <code>.password</code>. They will be added during <code>add()</code> and <code>set()</code> if not provided.
            </td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.add(id, password, model=this.model)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>true</code> if the new user was created.<br/>
                <hr/>
                <code>false</code> if the new user was not created (e.g. because the userID is already taken).<br/>
                <hr/>
            </td>
            <td>
                Creates a new user.<br/>
                Regardless of <code>model</code>, <code>model.id = id</code> and <code>model.password = password</code>.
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
                <code>model</code> of the user with the provided <code>id</code>.<br/>
                <hr>
                <code>undefined</code> if the user does not exist.<br/>
                <hr/>
                <code>false</code> if the user was unable to be retrieved (other).
                <hr/>
            </td>
            <td>Retrieves a user.</td>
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
            <td>Retrieves a list of all user <code>id</code>s.</td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.set(id, model)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>true</code> if the user was successfully updated.<br/>
                <hr>
                <code>undefined</code> if the user does not exist.<br/>
                <hr/>
                <code>false</code> if the user was unable to be updated (other).
                <hr/>
            </td>
            <td>
                Updates a user's <code>model</code>.<br/>
                <b>NOTE:</b> While the model's <code>password</code> can be updated using this method, it must be defined as a string.<br/>
                <b>NOTE:</b> The model's <code>id</code> cannot be updated through this method. To do so, you must delete and then create a user.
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
                <code>true</code> if the user was deleted.<br/>
                <hr/>
                <code>undefined</code> if the user was not deleted because it did not exist.<br/>
                <hr/>
                <code>false</code> if the user was not deleted (other).<br/>
                <hr/>
            </td>
            <td>Deletes a user.</td>
        </tr>
    </tbody>
</table>
☆ This method or property a requirement when providing your own implementation