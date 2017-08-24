``
Missing mapping for nested dynamic field results in error "failed to find nested object under path" #23551

https://github.com/elastic/elasticsearch/issues/23551

https://github.com/elastic/elasticsearch/blob/927111c91dac5e3cef868eead3cfe8fd4075bee5/core/src/main/java/org/elasticsearch/index/query/NestedQueryBuilder.java

엘라스틱에는 항목이 있고 그 항목들에는 번역이 있을 수 있다.
번역에는 이름, 티저, 태그의 필드가 있을 수 있다.
우리는 동적인 언어의 목록을 가지고 있으니, 우리는 번역되는 필드도 동적으로 해야한다.

탄성적인 색인 맵핑은 일반 문자열 필드에 대한 정의와 중첩된 태그 필드에 대한 정의가 있는 동적 템플릿이다.

`  "dynamic_templates": [`
    `{`
      `"tags": {`
        `"mapping": {`
          `"type": "nested",`
          `"properties": {`
            `"name": {`
              `"type": "string"`
            `},`
            `"weight": {`
              `"type": "integer"`
            `}`
          `}`
        `},`
        `"path_match": "translations.*.tags"`
      `}`
    `},`
  	`... [strings dynamic mapping]`
  `]`

문서에 index가 추가되었을 때, 맵핑 결과
` "properties": {`
    `...`
    `"translations": {`
      `"properties": {`
        `"fr": {`
          `"properties": {`
            `"name": {`
              `"type": "string",`
              `"fields": {`
                `"raw_lowercase": {`
                  `"type": "string",`
                  `"analyzer": "raw_lowercase"`
                `}`
              `},`
              `"analyzer": "standard-stopwords"`
            `},`
            `"tags" : {`
              `"type": "nested",`
              `"properties": {`
                `"name": {`
                  `"type": "string"`
                `},`
                `"weight": {`
                  `"type": "integer"`
                `}`
              `}`
            `}`
          `}`
        `},`
		`...[other langs]`
      `}`
    `}`
  `}`


> 다른점
`"translations": {`
      `"properties": {`
        `"fr": {`
`-----`
`"fields": {`
                `"raw_lowercase": {`
                  `"type": "string",`
                  `"analyzer": "raw_lowercase"`
                `}`
              `},`
              `"analyzer": "standard-stopwords"`
            `},`
            `"tags" : {`
              `"type": "nested",`
              `"properties": {`
                `"name": {`
                  `"type": "string"`
                `},`
  


이 문제는 특정한 언어를 포함되지 않은 필드가 있는 문서를 쿼리할 때 일어난다.
예를 들어, 한 개의 문서에 러시아어 번역본만 추가했고, 이 번역본에는 이름만 있으면 맵핑 결과는 다음과 같다.

 `       "ru": {`
          `"properties": {`
            `"name": {`
              `...`
            `}`
          `}`
        `}`

그런 다음 translations.ru.tags를 사용하는 쿼리를 실행하면 오류가 발생한다.
failed to find nested object under path [translations.ru.tags] 

중첩된 필드는 일반 문자열 필드와 같은 방식으로 무시되거나 동작을 허용하는 flag가 있어야 한다.