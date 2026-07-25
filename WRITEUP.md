# CampusSwap Security Writeup

## V1: SQL Injection

The first bug was SQL Injection in the login and search features. The problem was that the app was putting user input directly inside the SQL query. This is dangerous because an attacker can type SQL code as input and change what the database query does. In the login page, this allowed login bypass. In the search page, it allowed a UNION SELECT attack that leaked user credentials.

I fixed this by using parameterized queries. Instead of adding the username, password, or search term directly into the SQL string, I used `?` placeholders and passed the input separately. This makes the database treat the input as normal data, not SQL code. After the fix, normal login still works, but the injection attacks are blocked.

## V2: Stored XSS

The second bug was Stored XSS in the comments. The app saved the comment and then showed it again on the item page without escaping the comment body. Because of that, an attacker could post HTML or JavaScript, and it would run when another user viewed the item page.

I fixed this by escaping the comment body with the `esc()` function in `views.js`. This makes the browser display the comment as text instead of running it as code. I also added a Content Security Policy header to limit what scripts can run. I also made the session cookie `HttpOnly`, so JavaScript cannot read it directly. These defenses stop the XSS and also reduce the damage if something gets through.

## V3: CSRF

The third bug was CSRF in the wallet transfer feature. The transfer only depended on the user’s session cookie. Since browsers automatically send cookies with requests, an attacker could make another page that sends a transfer request while the victim is logged in.

I fixed this by adding a CSRF token to the session. The wallet form now includes the token as a hidden field, and the server checks it before allowing the transfer. If the token is missing or wrong, the request is rejected. I also set the cookie to `SameSite=Lax`, which helps stop cross-site requests from using the session cookie. After the fix, real transfers still work, but the forged CSRF request is blocked.