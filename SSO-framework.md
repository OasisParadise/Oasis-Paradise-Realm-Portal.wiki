The standard pattern for creating an email sign-in using an enterprise Connections Secure SSO framework involves exposing a /login endpoint that validates credentials against the secure identity provider and returns an encrypted token or session cookie. [1] 
## Implementation Architecture

[ Frontend Client ] --( Email / Password )--> [ Secure API Gateway ] --( Proxy Request )--> [ Connections SSO Core ]
[ Frontend Client ] <--( JWT / Auth Cookie )-- [ Secure API Gateway ] <--( Validate & Issue )-- [ Connections SSO Core ]

## 1. Configure the SSO Framework Configuration
Define the core connectivity settings for your secure Single Sign-On (SSO) framework provider in your backend server module.

// config/sso.jsconst SSOConfig = {
  issuerBaseURL: process.env.SSO_ISSUER_URL || 'https://connections.internal',
  clientId: process.env.SSO_CLIENT_ID,
  clientSecret: process.env.SSO_CLIENT_SECRET,
  scope: 'openid email profile',
  tokenEndpoint: '/oauth/v2/token'
};

module.exports = SSOConfig;

## 2. Create the Backend /login Controller
Handle incoming email and password payloads, forwarding them securely using mutual TLS (mTLS) or encrypted request headers to the backend provider database. [2] 

// controllers/authController.jsconst axios = require('axios');const ssoConfig = require('../config/sso');

exports.signInWithEmail = async (req, res) => {
  const { email, password } = req.body;

  // 1. Basic validation
  if (!email || !password) {
    return res.status(400).json({ error: 'Email and password are required.' });
  }

  try {
    // 2. Exchange credentials with the Connections Secure SSO engine
    const ssoResponse = await axios.post(`${ssoConfig.issuerBaseURL}${ssoConfig.tokenEndpoint}`, {
      grant_type: 'password',
      username: email,
      password: password,
      client_id: ssoConfig.clientId,
      client_secret: ssoConfig.clientSecret,
      scope: ssoConfig.scope
    }, {
      headers: { 'Content-Type': 'application/json' }
    });

    // 3. Issue HttpOnly security cookie containing the session token
    const { access_token, refresh_token, expires_in } = ssoResponse.data;
    
    res.cookie('sso_token', access_token, {
      httpOnly: true,
      secure: true, // Requires HTTPS
      sameSite: 'strict',
      maxAge: expires_in * 1000
    });

    return res.status(200).json({ success: true, message: 'Authentication successful.' });

  } catch (error) {
    const status = error.response?.status || 500;
    const message = error.response?.data?.error_description || 'SSO Authentication failed.';
    return res.status(status).json({ error: message });
  }
};

## 3. Build the User Login API Route
Expose the backend route to accept requests from your front-end components. [3, 4] 

// routes/auth.jsconst express = require('express');const router = express.Router();const authController = require('../controllers/authController');

router.post('/login', authController.signInWithEmail);

module.exports = router;

If you are dealing with a specific enterprise system, let me know:

* Which backend stack are you using? (Node.js/Express, Python/FastAPI, Spring Boot, or .NET?)
* Is your framework built on standard OAuth 2.0 / OIDC flow or a proprietary enterprise SDK?

I can modify this setup into a copy-paste snippet for your runtime framework.

[1] [[https://github.com](https://github.com/murilolivorato/laravel_sso)](https://github.com/murilolivorato/laravel_sso)
[2] [[https://dev.to](https://dev.to/divingsquid786/guide-on-building-a-full-stack-authentication-system-with-python-and-nextjs-1edh)](https://dev.to/divingsquid786/guide-on-building-a-full-stack-authentication-system-with-python-and-nextjs-1edh)
[3] [[https://medium.com](https://medium.com/@parfaitkouess/how-to-fix-aadsts500207-the-account-type-cant-be-used-for-the-resource-you-re-trying-to-access-7dd50a4e6901)](https://medium.com/@parfaitkouess/how-to-fix-aadsts500207-the-account-type-cant-be-used-for-the-resource-you-re-trying-to-access-7dd50a4e6901)
[4] [[https://learn.microsoft.com](https://learn.microsoft.com/en-us/azure/app-service/tutorial-connect-app-app-graph-javascript)](https://learn.microsoft.com/en-us/azure/app-service/tutorial-connect-app-app-graph-javascript)