# Overview

A URL prefix is used for building object IDs. It is explicitly set as the environment variable `IIIF_HOST_URL`.
For example, `http://annotations.ten-thousand-rooms.yale.edu`.

## Document Conventions

We will follow the Bash parameter substitution syntax. For example, it a command example contains `${my_file}`, it means that whole string is to be replaced with an actual value, say, a file name.

# Endpoints

## Get layers
Request:
```
GET /layers
GET /layers?group_id=${group_id}
```
Response:
```
[
  { "@id": "${layer_id}", "label": "${label}" },
  ...
]
```

Consequence:
```
```

## Create annotation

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
