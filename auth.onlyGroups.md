`auth.onlyGroups` allows developers to whitelist users of certain groups for a set of pages.

If a non-user attempts to access a restricted page, they will be met with a `401 - Unauthorized` response.

If a user attempts to access a page they do not have access to, they will be met with a `403 - Forbidden` response.

It is important to note that unauthorized requests will not reach the defined endpoint.

# Method
<table>
<tr>
    <td><code>auth.onlyGroups()</code></td>
    <td>Only logged in users in <b>at least one<b> group</td>
</tr>
<tr>
    <td><code>auth.onlyGroups("a", "b", "c"...)</code></td>
    <td>Only users in the groups provided</td>
</tr>
<tr>
    <td><code>auth.onlyGroups(["a", "b", "c"...])</code></td>
    <td>Only users in groups in the provided array</td>
</tr>
</table>

## Response codes
<table>
<tr>
    <td><code>200</code></td>
    <td>Authorized</td>
</tr>
<tr>
    <td><code>401</code></td>
    <td>Unauthorized (not logged in)</td>
</tr>
<tr>
    <td><code>403</code></td>
    <td>Forbidden (logged in, not in a whitelisted group)</td>
</tr>
</table>

## Example
<pre><code>
app.use("/users", auth.onlyGroups("manager"));

app.get("/users", (req, res) => {
    res.send(auth.users.all());
});
</code></pre>