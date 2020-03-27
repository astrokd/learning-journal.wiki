# Reading: `<Login />` and `<Auth />`

- [Reading: <Login /> and <Auth />](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-34/DISCUSSION.md)

## Auth and Rbac
- Problem:
  - valid user
  - what is users auth for
  - How to determine, token, api

- the `<Auth />` component
  - Based on the users permissions and login status

With the below The div only shows if you are logged in.
```JS
  <Auth>
    <div />
  </Auth>
```
The div only shows if you are logged in AND have read permissions.
```JS
  <Auth capability="read">
    <div />
  </Auth>
```