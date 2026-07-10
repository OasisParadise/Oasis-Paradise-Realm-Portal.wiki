If your goal is a **GitHub-themed login page** for your OASIS Gateway (rather than logging users into GitHub directly), here's a production-friendly HTML/CSS template. It creates a polished login interface that can later be connected to your backend authentication (OAuth, GitHub App, or another identity provider).

> **Important:** This is **only the frontend**. It does **not** perform authentication by itself. Real login should be handled server-side (or by an OAuth provider), and you should never embed GitHub personal access tokens or secrets in HTML, CSS, or JavaScript.

## `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>OASIS Secure Gateway</title>

    <link rel="stylesheet" href="style.css">
</head>
<body>

<div class="login-box">

    <div class="logo">
        <h1>OASIS</h1>
        <p>Secure Gateway</p>
    </div>

    <form action="/auth/github" method="GET">

        <input
            type="email"
            placeholder="Email"
            required>

        <input
            type="password"
            placeholder="Password"
            required>

        <button class="login-btn">
            Sign In
        </button>

        <button class="github-btn"
                formaction="/auth/github">

            Continue with GitHub

        </button>

    </form>

</div>

</body>
</html>
```

---

## `style.css`

```css
/* ==========================================
   OASIS Secure Gateway
   GitHub Style Login
========================================== */

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{

    background:#0d1117;

    color:#f0f6fc;

    font-family:
    -apple-system,
    BlinkMacSystemFont,
    "Segoe UI",
    Helvetica,
    Arial,
    sans-serif;

    display:flex;

    justify-content:center;

    align-items:center;

    height:100vh;

}

/* Login Card */

.login-box{

    width:420px;

    padding:40px;

    background:#161b22;

    border:1px solid #30363d;

    border-radius:12px;

    box-shadow:
    0 0 25px rgba(0,255,255,.08);

}

/* Logo */

.logo{

    text-align:center;

    margin-bottom:30px;

}

.logo h1{

    color:#58a6ff;

    font-size:34px;

    letter-spacing:3px;

}

.logo p{

    color:#8b949e;

}

/* Inputs */

input{

    width:100%;

    padding:14px;

    margin-bottom:18px;

    background:#0d1117;

    border:1px solid #30363d;

    border-radius:6px;

    color:white;

    font-size:15px;

}

input:focus{

    outline:none;

    border-color:#58a6ff;

    box-shadow:
    0 0 10px rgba(88,166,255,.35);

}

/* Buttons */

button{

    width:100%;

    padding:14px;

    border:none;

    cursor:pointer;

    border-radius:6px;

    font-size:15px;

    transition:.25s;

}

.login-btn{

    background:#238636;

    color:white;

    margin-bottom:12px;

}

.login-btn:hover{

    background:#2ea043;

}

.github-btn{

    background:#21262d;

    color:white;

    border:1px solid #30363d;

}

.github-btn:hover{

    background:#30363d;

}

/* Responsive */

@media(max-width:480px){

.login-box{

    width:94%;

}

}
```

---

## Recommended secure architecture

Instead of submitting passwords directly to GitHub, use an OAuth flow:

```
Browser
    │
    ▼
OASIS Gateway
    │
    ▼
GitHub OAuth
    │
    ▼
GitHub Authorization
    │
    ▼
OASIS Backend
    │
    ▼
Secure Session (HttpOnly Cookie)
```

For a production deployment, consider these practices:

* Use **GitHub OAuth Apps** or **GitHub Apps** for "Continue with GitHub."
* Keep your GitHub client secret on the server only.
* Use **HTTPS** everywhere.
* Store sessions in **HttpOnly**, **Secure** cookies rather than exposing access tokens to frontend JavaScript.
* Protect the application with your reverse proxy (Caddy), Anubis (if desired), and appropriate rate limiting and logging.

This frontend can plug cleanly into the Docker/Caddy/Anubis architecture you've been designing.
