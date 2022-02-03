`auth.groups` is responsible for maintaining a list of groups and information regarding them. By default, `auth.groups` is set to an instance of `GroupManager`.

The default `GroupManager` only uses in-memory storage, and so shutting down the server will cause data to be lost. It is intended for testing and rapid development. 

As with the other managers, `auth.groups` may be set to a developer-provided object, though it is necessary that the new `auth.groups` has the same functions available as the default `GroupManager`, and that they return the same expected values. Extra functionality may be added with no affect to `express-auth`.


**NOTE:** While it is not necessary that custom group models be supported by a developer provided user manager, it is imperative that the `get` function returns an object with an `id` a `users` list. 


# Properties & Methods
<table style="width: 100%;">
    <thead>
        <tr>
            <th>Method/Property</th>
            <th>Returns/Type</th>
            <th>Description
    <tbody>
        <tr>
            <td>
                <h4>
                    <pre><code>.model</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <pre>
{ 
    "id": "string", ☆
    "users": ["string",...], ☆
    ...
}
</pre>
                <hr/>
            </td>
            <td>
                Default model for <code>.new(...)</code>.<br/>
                <b>NOTE:</b> Internally, <code>model</code> will always have <code>.id</code> and <code>.users[]</code>. They will be added during <code>new()</code> and <code>set()</code> if not provided.
            </td>
        </tr>
        <tr>
            <td>
                <h4>☆
                    <pre><code>.new(id, users=[], model=this.model)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>true</code> if the new group was created.<br/>
                <hr/>
                <code>false</code> if the new group was not created (e.g. because the groupID is already taken).<br/>
                <hr/>
            </td>
            <td>
                Creates a new user.<br/>
                Regardless of <code>model</code>, <code>model.id = id</code> and <code>model.password = password</code>.<br/>
                <b>NOTE:</b> There is no validation of <code>userID</code>s: adding an ID not in <code>auth.users</code> will still work.
            </td>
        </tr>
        <tr>
            <td>
                <h4>☆
                    <pre><code>.get(id)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>model</code> of the group with the provided <code>id</code>.<br/>
                <hr>
                <code>undefined</code> if the group does not exist.<br/>
                <hr/>
                <code>false</code> if the group was unable to be retrieved (other).
                <hr/>
            </td>
            <td>Retrieves a group.</td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.with(userID)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>[string]</code> of the<code>id</code>s of the groups with the given <code>userID</code>.<br/>
                <hr>
                <code>undefined</code> if the <code>userID</code> was <code>undefined</code>.<br/>
                <hr/>
            </td>
            <td>Retrieves a list groups that the given <code>userID</code> is in.</td>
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
            <td>Retrieves a list of all group <code>id</code>s.</td>
        </tr>
        <tr>
            <td>☆
                <h4>
                    <pre><code>.set(id, model)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>true</code> if the group was successfully updated.<br/>
                <hr>
                <code>undefined</code> if the group does not exist.<br/>
                <hr/>
                <code>false</code> if the group was unable to be updated (other).
                <hr/>
            </td>
            <td>
                Updates a group's <code>model</code>.<br/>
                <b>NOTE:</b> While the model's <code>users</code> can be updated using this method, it must be defined as an array.<br/>
                <b>NOTE:</b> The model's <code>id</code> cannot be updated through this method. To do so, you must delete and then create a group.
            </td>
        </tr>
        <tr>
            <td>
                <h4>☆
                    <pre><code>.del(id)</code></pre>
                </h4>
            </td>
            <td>
                <hr/>
                <code>true</code> if the group was deleted.<br/>
                <hr/>
                <code>undefined</code> if the group was not deleted because it did not exist.<br/>
                <hr/>
                <code>false</code> if the group was not deleted (other).<br/>
                <hr/>
            </td>
            <td>Deletes a group.</td>
        </tr>
    </tbody>
</table>
<b>☆<b> This method or property a requirement when providing your own implementation