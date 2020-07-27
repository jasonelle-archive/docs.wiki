If you want to call/sms a phone number you can use the `$href`
with the `tel:` or `sms:` and the `app` view.

```json
{
    "type": "$href",
    "options": {
        "url": "tel:18888888888",
        "view": "app",
        "transition": "modal"
    }
}
```

> Note: This feature only works on devices that can make
> app calls. So simulators like the iOS can't test this.
> Use a real smartphone for this functionality.
- Possible Values (Some of them): `sms:, tel:, mailto:, facetime:, facetime-audio:`.
- Apple Docs: [https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007899](https://developer.apple.com/library/archive/featuredarticles/iPhoneURLScheme_Reference/Introduction/Introduction.html#//apple_ref/doc/uid/TP40007899).
