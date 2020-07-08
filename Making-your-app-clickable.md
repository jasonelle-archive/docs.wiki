A static app isn't interesting at all. Make yours go places with `action `and `href`

A clickable icon would look like this (assuming looping through a data set):

`"components": [{
 "type": "image",
 "url": "{{icon}}", "style": {
      "width": "45",
      "height": "45"
      },
"href": {
"url": "{{url}}",
"view": "web"
}]`