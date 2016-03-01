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
