```
curl 'https://socatel-graphql/graphql' -H 'Accept-Encoding: gzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: file://' -H 'user-agent: JS GraphQL' -H 'Authorization: Basic <base64hash>' --data-binary '{"query":"query {\n  posts(limit: 5) {\n    identifier\n    description\n    creationDate\n    language\n    numLikes\n    numReplies\n    location {\n      name\n      alternateName\n      countryCode\n    }\n    owner {\n      identifier\n      title\n      description\n      webLink\n      language\n      numLikes\n    }\n    creator {\n      name\n      username\n    }\n    topics\n  }\n}\n"}' --compressed
```

```
curl 'https://socatel-graphql/graphql' -H 'Accept-Encoding: gzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: file://' -H 'user-agent: JS GraphQL' -H 'Authorization: Basic <base64hash>' --data-binary '{"query":"query {\n  postById(identifier: \"1101908829393113088\") {\n    description\n    creationDate\n    language\n    numLikes\n    numReplies\n    topics\n    location {\n      name\n      alternateName\n      countryCode\n    }\n    owner {\n      identifier\n      title\n      description\n      webLink\n      language\n      numLikes\n    }\n    creator {\n      name\n      username\n    }\n  }\n}"}' --compressed
```

```
curl 'https://socatel-graphql/graphql' -H 'Accept-Encoding: gzip, deflate, br' -H 'Content-Type: application/json' -H 'Accept: application/json' -H 'Connection: keep-alive' -H 'DNT: 1' -H 'Origin: file://' -H 'user-agent: JS GraphQL' -H 'Authorization: Basic <base64hash>' --data-binary '{"query":"{\n  __type(name: \"Post\") {\n    name\n    fields {\n      name\n      type {\n        name\n        kind\n      }\n    }\n  }\n}"}' --compressed
```