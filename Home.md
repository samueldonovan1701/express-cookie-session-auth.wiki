`express-auth` is a simple, customizable authentication and authorization manager for express-based applications.

While `express-auth` provides default in-memory user, group, and session managers, these can easily be overridden with developer-provided interfaces.



# Usage

## Setup
<pre><code>
</code></pre>

# Dependencies

### <a href="https://expressjs.com/">Express</a>
`express-auth` is built specifically to be used with Express web framework for Node.js

Express is distributed under the <a href="https://creativecommons.org/licenses/by-sa/3.0/us/">Creative commons license</a>.

### <a href="https://www.npmjs.com/package/cookie-parser">cookie-parser</a>
`express-auth` uses cookies to track sessions, and `cookie-parser` makes this easier, as well as allow for the use of signed cookies.

`cookie-parser` is distributed under the <a href="https://github.com/expressjs/cookie-parser/blob/HEAD/LICENSE">MIT license</a>.

### <a href="https://expressjs.com/en/api.html#express.json">express.json()</a> (optional)
Used by the `auth.login.endpoint` for the username and password. Does not need to be used if `auth.login.endpoint` is never used.

This module is included with Express.

# License
This work is licensed under a <a href="http://creativecommons.org/licenses/by-sa/3.0/us/">Creative Commons Attribution-ShareAlike 3.0 United States License</a>.

