# graphql

```
|        _/
|    ___/    my school data
|  _/        drawn as charts
|_/
'----------
```

A profile page for Zone01 Oujda students. Log in with your school account and it reads your data with GraphQL and draws it. There are no libraries here, the charts are plain SVG made in JavaScript.

## What it shows

- Your total XP
- A graph of your XP over time
- Your skills as bars
- Your audit ratio

It also has a light and dark theme.

## Run it

It is a static site, so any small server works:

```sh
git clone https://github.com/x3alone/graphql
cd graphql
python3 -m http.server 8000
```

Then open `http://localhost:8000`. You need a Zone01 Oujda account to log in.

## Files

| File | Job |
|---|---|
| `login.js` | signs you in and keeps the token |
| `profile.js` | asks for the data and draws the charts |
| `utils.js` | small helpers for the page |

---

More of my stuff: [cxceed](https://x3alone.github.io/cxceed/)
