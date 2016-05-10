# Server

URL prefix: `http://annotations.its.yale.edu`

# Create

## Create an annotation

Request:
```
POST ${prefix}/annotations

# Payload(JSON): 
{
  "layer_id": "http://annotations.its.yale.edu/iiif/book1/layer/transcription",
  "annotation": {
    "@type": "oa:Annotation",
    "motivation": "oa:commenting",
    "resource": {
      "@type": "dctypes:Text",
      "format": "text/html",
      "chars": "<p>Test</p>",
    },
    "on": {
      "@type": "oa:SpecificResource",
      "source": "http://manifests.its.yale.edu/iiif/book1/canvas/p1",
      "selector": {
        "@type": "oa:FragmentSelector",
        "value": "xywh=206,231,61,280"
      }
    }
  }
}
```

# Retrieve annotations

## /getAnnotations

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

# Update annotation

## /annotation

Request:
```
PUT ${prefix}/annotations

# Payload(JSON): an `oaAnnotation` object
```

# Delete annotation

## /annotations

Request:
```
DELETE ${prefix}/annotations/${hash}  # The whole URL is the ID of the annotation.
```

# Retrieve layers

## /layers
Request:
```
GET ${prefix}/layers
```
