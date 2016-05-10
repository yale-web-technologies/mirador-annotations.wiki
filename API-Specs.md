# Overview

URL prefix: `http://ten-thousand-rooms.herokuapp.com`

# Annotations

## Create

Request:
```
POST ${prefix}/annotations

# Payload(JSON): an `oaAnnotation` object
```

## Read

Request:
```
GET ${prefix}/getAnnotations?canvas_id=${canvas_id}
```

Response:

OLD
```
[
  {
    "layer_id" : "${layer_id_1},
    "annotations" : [
      ...
    ]
  }
]
```

NEW
```
[
  [
    {
      "@context": "http://iiif.io/api/presentation/2/context.json",
      "@id": "http://annotations.its.yale.edu/iiif/book1/list/p1",
      "@type": "sc:AnnotationList",
      "resources": [
        {
          "@type": "oa:Annotation",
          "motivation": "oa:commenting",
          "resource": {
            "@type": "dctypes:Text",
            "format": "text/html"
          }
        }
      ]
      "on": "http://manifests.its.yale.edu/iiif/book1/canvas/p1"
      "within": {
        "@id": "http://annotations.its.yale.edu/iiif/book1/layer/transcription",
        "@type": "sc:Layer",
        "label": "Transcription"
      }
    }
  ]
]
```

## Update

Request:
```
PUT ${prefix}/annotations

# Payload(JSON): an `oaAnnotation` object
```

## Delete

Request:
```
DELETE ${prefix}/annotations/${hash}  # The whole URL is the ID of the annotation.
```

# Layers

## Read
Request:
```
GET ${prefix}/layers
```
