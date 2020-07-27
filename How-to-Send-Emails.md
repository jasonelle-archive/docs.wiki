The principle is the same as calling a phone number. 
Use `mailto:` address in the url to trigger the mail app.

```json
{
    "type": "$href",
    "options": {
        "url": "mailto:hi@jasonelle.com",
        "view": "app",
        "transition": "modal"
    }
}
```

- RFC: [https://www.ietf.org/rfc/rfc2368.txt](https://www.ietf.org/rfc/rfc2368.txt)