#### SOP Same Origin Policy

A mechanism implemented in modern web browsers that stops Websites from reading or writing to each other except if they have identical:

1. Protocol
2. Host
3. Port

## XSS Overview

- Injecting or Having control over another website’s JavaScript that is viewed by another user. Consequently, they bypass the **Same-Origin Policy (SOP)**
- Client-Side vulnerability

#### Types
> Differ in how the payload travels before it gets delivered to the victim user

1. Reflected
	- User input returned without being stored in any database but only processed server-side and returned to user and only embedded in their version of the page only
	- Map: Code → Server ==reflects== into response → User's browser
	- Victim Interaction: Click on the malicious links of script-embedded page
	- Victim Range: Only users who opens the exact malicious link
	  ![[Pasted image 20261214013958.png|181]]

2. ==🔴Stored==
   
	- Input is permanently stored on a server and retrieved/rendered unsafely
	- Map: Code -> Application server's ==Database== -> Victim User
	- Victim Interaction: ==🔴Least==, View a page & every time a user access the XSS executes in their browser
	- Victim Range: ==🔴Any visitor== ![[Pasted image 20261214013310.png|363]]

3. Blind 
	- Stored XSS that is executed in another part of the application e.g. sending message to support staff. Not being sanitized in rendering to admin's page with same least victim interaction needed
	- Hard to detect since no reflection response, but as critical as regular stored 
	- Victim Range: Less, as admins or so

4. Dom-based XSS
	- Reflected XSS that targets the DOM directly when a page takes user-supplied data
	- Does not require server involvement, executes in browser directly when user input modifies the source code of the page
	- Code/Script is both stored and executed in the browser
	![[Pasted image 20261214014703.png|378]]
	- Both a “source”:`window.location.hash` and a “sink”:`document.write` must be present in the browser DOM. Generally, the source is a DOM object capable of storing text, and the sink is a DOM API capable of executing a script stored as text. Because DOM XSS never touches a server, it is nearly impossible to detect with static analysis tools or any other type of popular scanner

5. Mutation - MXSS
	- At its core, mXSS functions by making use of filter-safe payloads that eventually mutate into unsafe payloads after they have passed filtration
	- Payload looks safe/sanitized at input, but the browser's HTML parser rewrites it into something dangerous when the DOM re-parses already-inserted content (e.g. via `innerHTML`)
	- Map: Code → Sanitizer passes it as safe → Browser's own parsing/serialization mutates it → Executes
	- Victim Interaction: Least, same as Stored, since it fires on normal render
	- Victim Range: Any visitor; bypasses sanitizers that only check input, not re-parsed output

6. Self XSS
	- Victim is tricked into pasting/executing the malicious payload themselves (e.g. into their own browser console or search bar), not an actual app vulnerability
	- Map: Attacker's social engineering → Victim's own action → Victim's own browser
	- Victim Interaction: Most, victim must actively paste/run the payload
	- Victim Range: One, only the person who pastes it; not exploitable against anyone else

#### Places

1. Input (uname, passwd)
2. Parameters
3. Comments
4. Images
5. Redirection
6. Support messages

#### Reasons

1. Lack of input validation and sanitization
2. Lack of output encoding: For the HTML part, it is critical to properly encode characters such as `<`, `>`, `"`, `'`, and `&` into their respective HTML encoding. For JavaScript, special attention should be given to escape `'`, `"`, and `\`. Failing to encode user-supplied data correctly is a leading cause of XSS vulnerabilities.
3. Improper use of security headers: For example, Content Security Policy (CSP) mitigates XSS risks by defining which sources are trusted for executable scripts. A misconfigured CSP, such as overly permissive policies or the improper use of `unsafe-inline` or `unsafe-eval` directives, can make it easier for the attacker to execute their XSS payloads.
4. Framework and language vulnerabilities
5. Third-party libraries

#### Implications

1. Session hijacking
2. Phishing and credential theft
3. Social engineering
4. Content manipulation and defacement
5. Data exfiltration
6. Malware installation

[https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/XSS_Filter_Evasion_Cheat_Sheet.html)