```
DELETE /questions
```
```
POST /questions/_close
POST /questions/_open
```
```
GET /_cat/count/questions

GET /questions/_doc/563305ccc19e60483a8f06bf
GET /questions/_search
{
  "query": {
    "match": {
      "categories": {
        "query": "명예훼손/모욕"
      }
    }
  }
}

GET /questions/_mapping
```
```
PUT /questions
{
  "settings": {
    "analysis": {
      "tokenizer": {
        "korean_nori_tokenizer": {
          "type": "nori_tokenizer",
          "decompound_mode": "mixed"
        }
      },
      "analyzer": {
        "nori_analyzer": {
          "type": "custom",
          "tokenizer": "korean_nori_tokenizer"
        }
      }
    }
  }
}
```

```
GET /questions/_count
{
  
}
```
```
PUT /questions/_mappings
{
  "properties": {
    "number": {
      "type": "integer"
    },
    "createdAt": {
      "type": "date"
    },
    "updatedAt": {
      "type": "date"
    },
    "editedAt": {
      "type": "date"
    },
    "title": {
      "type": "text",
      "analyzer": "nori_analyzer"
    },
    "body": {
      "type": "text",
      "analyzer": "nori_analyzer"
    },
    "rejectFlag": {
      "type": "boolean"
    },
    "viewCount": {
      "type": "integer"
    },
    "categories": {
      "type": "keyword",
      "ignore_above": 30
    }
  }
}
```
```
GET /questions/_search
{
  
}
```
```
PUT /questions/_settings
{
    "index" : {
        "refresh_interval" : "-1"
    }
}
```