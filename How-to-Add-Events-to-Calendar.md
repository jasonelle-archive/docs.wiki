You can add events to the calendar by linking to an `ics` file
and using the `$href` action with the `app` view. You can also
use the `web` view to show the calendar details before adding it.

This file can be stored (or generated) in a server or in local `file://`.

```json
{
  "type": "$href",
  "options": {
      "url": "http://host/calendar.ics",
      "view": "app",
      "transition": "modal"
  }
}
```

More info about the `ics` files 

- [https://tools.ietf.org/html/rfc5545](https://tools.ietf.org/html/rfc5545).

- [https://en.wikipedia.org/wiki/ICalendar](https://en.wikipedia.org/wiki/ICalendar).

You can create `ics` files by using software like *Apple Calendar*, *Google Calendar*
or any application that support this filetype. 

- [https://en.wikipedia.org/wiki/List_of_applications_with_iCalendar_support](https://en.wikipedia.org/wiki/List_of_applications_with_iCalendar_support).
