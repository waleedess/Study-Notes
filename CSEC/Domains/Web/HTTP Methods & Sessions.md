# HTTP Request Methods
---

1. `GET` => Requests a resource from the server without changing it
2. `POST` => Submits data to the server, usually to create a new resource or trigger processing
3. `PUT` => Stores submitted data at the requested URL, replacing the current resource or creating it if it doesn’t exist. Replacing returns a success status such as `200` or `204`, and creating returns `201`
4. `HEAD` => Same as `GET` but only requests the headers and ignores the body
5. `PATCH` => Partially updates a resource with submitted data. The server must support it. Servers advertise the patch formats they accept with the `Accept-Patch` response header
6. `OPTIONS` => Asks the server which request methods it allows for a resource. The response lists them, usually in the `Allow` header
7. `TRACE` => Primarily used for debugging. The server echoes back the request it received. Many servers disable it because it can be abused 
8. `CONNECT` => Opens a two-way tunnel between the client and the server, typically through a proxy, commonly used for HTTPS
9. `DELETE` => Removes the resource at the given URL
   
#### Idempotent & Non-idempotent

> Idempotent means that sending the same request several times leaves the server in the same state as sending it once

| Idempotent                                                                                                                                                                                                                  | Non-idempotent                                      |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`, `TRACE`                                                                                                                                                                          | `POST`, `PATCH`, `CONNECT`                          |
| -> 10 `PUT` requests submitted => 10 overwrites on the same resource<br>-> 2 `DELETE` requests submitted => 1st: returns `200` and deletes the resource, 2nd: returns `404`, but the resource is still deleted ⇒ Idempotent | -> 10 `POST` requests submitted => 10 new resources |


# Stateless & Stateful HTTP
---

| Stateful                                                                                                                                                                                | Statless                                                                                             |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Server keeps track of clients action, profile, images, preferences & etc. to remember about the HTTP session created between client's web browser and a specific web server             | Server does not keep track of information between the requests                                       |
| Uses small text files `COOKIES` that are stored client side including site, security preferences, authentication information, etc.<br>Servers also save some in a cache or in databases | Eliminates the need for server resources to manage sessions                                          |
| Client sends a session ID (usually in a cookie) with each request so the server can find its stored data.                                                                               | Each request must contain all the authorization information, such as a key or header                 |
| Harder to scale: sessions live on the server or in a shared store, so requests may need to reach the same server                                                                        | Easy to scale: any server can handle a request, because no session is stored on one specific server. |
| **Authentication Examples:** login session cookie                                                                                                                                       | **Authentication Examples:** JWT sent in the Authorization header                                    |

# Sessions & Cookies
---

| Sessions           | Cookies                                     |
| ------------------ | ------------------------------------------- |
| Server-side stored | Browser stored                              |
|                    | Manages session, Personalization & Tracking |
|                    | Easily manipulated by hackers               |
## Sessions & Cookies

HTTP is stateless, so sessions and cookies let the server remember who you are.

**Flow:** Login → server creates a session → sends `Set-Cookie: SESSIONID=abc123` → browser returns `Cookie: SESSIONID=abc123` on each matching request → server looks up the session.

|                | Sessions                                        | Cookies                                                         |
| -------------- | ----------------------------------------------- | --------------------------------------------------------------- |
| Stored         | Server side (memory, files, DB, Redis)          | Client side (browser)                                           |
| Contains       | User ID, role, cart, CSRF token                 | Session ID, preferences, tracking IDs, tokens                   |
| Used for       | Keeping login state                             | Session management, personalization, tracking                   |
| Client control | Holds only the ID, can't directly edit the data | Can read, edit, delete or forge                                 |
| Size           | Limited by the server                           | About 4 KB per cookie                                           |
| Lifetime       | Idle and absolute timeouts                      | `Expires` / `Max-Age`, otherwise until the browser session ends |
| Main risk      | ID stolen, guessed or fixed                     | Theft, tampering, being sent cross-site                         |

### Cookie attributes

| Attribute | Effect | If missing or weak |
|---|---|---|
| `HttpOnly` | JavaScript can't read it | XSS can steal the cookie |
| `Secure` | Sent only over HTTPS | Can leak over plain HTTP |
| `SameSite=Strict` | Not sent on cross-site requests | More CSRF exposure |
| `SameSite=Lax` | Sent cross-site only on top-level safe navigation (GET) | State-changing GETs stay vulnerable |
| `SameSite=None` | Sent cross-site, requires `Secure` | CSRF needs other defenses |
| `Domain` | Includes subdomains when set | A weak subdomain can receive the cookie |
| `Path` | Limits which paths receive it | Not a real security boundary |
| `__Host-` prefix | Requires `Secure`, `Path=/`, no `Domain` | Subdomains may overwrite the cookie |

### Attacks

| Attack | Idea |
|---|---|
| Session hijacking | Steal a valid ID (XSS, sniffing, logs, URL) and reuse it |
| Session fixation | Attacker sets the victim's ID before login, and it isn't changed after |
| Session prediction | IDs are sequential or low-entropy |
| CSRF | Browser attaches the cookie to a forged request |
| Cookie tampering | Changing values like `role=user` to `role=admin` |
| Cookie tossing | A subdomain plants a cookie for the parent domain |
| JWT flaws | Signature not verified, `alg: none`, weak HMAC secret |
| Insecure deserialization | Server deserializes an object stored in a cookie |

### Testing checklist

- [ ] Check `HttpOnly`, `Secure`, `SameSite`, `Domain`, `Path`
- [ ] Decode values (Base64, URL, hex, JWT)
- [ ] Modify values and watch the response
- [ ] Compare the session ID before and after login
- [ ] Replay the old cookie after logout and password change
- [ ] Test idle and absolute timeouts
- [ ] Check that IDs never appear in URLs
- [ ] Analyze randomness with Burp Sequencer
- [ ] Remove or swap CSRF tokens
- [ ] Use two accounts to test access control

**Tools:** Burp Suite (Proxy, Repeater, Sequencer, Decoder), browser DevTools (Application/Storage), jwt_tool, hashcat (`-m 16500` for JWT)

### Defenses

- Long random IDs from a secure generator
- New session ID after login and privilege change
- Invalidate sessions server-side on logout
- `HttpOnly`, `Secure`, `SameSite`
- CSRF tokens
- Never trust client data without server-side validation