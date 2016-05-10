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
    },
    "partOf": "http://annotations.its.yale.edu/iiif/book1/annotation/${hash}"
  }
}
```

# Read

## Get all annotations for a canvas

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

## Get all layers for the user/project (?)
Request:
```
GET ${prefix}/layers
```

# Update

## Update an annotation

Request:

```
PUT ${prefix}/annotations

# Payload(JSON): an `oaAnnotation` object
```

## Update an annotation with layer

Request:
```
PUT ${prefix}/annotations?layer_id="http://annotations.its.yale.edu/iiif/book1/layers/transcription"

# Payload(JSON): an `oaAnnotation` object
```

# Delete

## Delete an annotation

Request:
```
DELETE ${prefix}/annotations/${hash}  # The whole URL is the ID of the annotation.
```
