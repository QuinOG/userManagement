<div align="center">

# User Management API

**Node.js and Express authentication and session-protected API built for the IBM Node.js and Express lab.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Express 4](https://img.shields.io/badge/Express-4.18-000000?style=flat-square&logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT_%2B_Session-2563EB?style=flat-square)
![License](https://img.shields.io/badge/License-Apache_2.0-blue?style=flat-square)

[Endpoints](#endpoints) · [Local setup](#local-setup) · [Known issue](#known-issue)

</div>

---

This repository implements an Express 4 server (`index.js`) with in-memory user registration, JWT-backed session login, and authentication middleware guarding `/friends` routes.

## Endpoints

| Method | Path | Behavior |
| --- | --- | --- |
| `POST` | `/register` | Validates `username` and `password` in the JSON body, rejects duplicate usernames with `404`, and appends new credentials to an in-memory `users` array. |
| `POST` | `/login` | Verifies credentials, signs a JWT with a 60-second expiry, and stores `{ accessToken, username }` in `req.session.authorization`. |
| `ALL` | `/friends/*` | Middleware reads `req.session.authorization.accessToken`, verifies the JWT, attaches `req.user`, and forwards to the friends router (`403` when missing or invalid). |

## Local setup

```bash
git clone https://github.com/QuinOG/userManagement.git
cd userManagement
npm install
npm start
```

`npm start` runs `nodemon index.js` on port `5000`.

## Known issue

> [!WARNING]
> Line 4 of `index.js` imports `./router/friends.js`, which is not committed in this repository. Running `npm start` as-is throws `MODULE_NOT_FOUND` until a `router/friends.js` Express router is added or that import is removed.

## Project structure

```text
userManagement/
├── index.js        Express server, /register, /login, and /friends JWT middleware
├── package.json    Dependencies (express, express-session, jsonwebtoken, nodemon)
└── LICENSE         Apache License 2.0
```

## License

This repository includes an [Apache License 2.0](LICENSE) file (`package.json` currently lists `MIT`).
