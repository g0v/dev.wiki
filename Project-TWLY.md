##  公報 parser 

包含院會紀錄、委員會紀錄、質詢事項等等.

原始格式是 .doc 檔, 目前由@cloak把 .doc 處理成純文字檔的raw data.
之後再做Structure Parse 轉成 markdown, 最後再針對 markdown做 Semantic
分析產生成 json。

成員
- cloak
- kcwu
- hychen

聯絡方式:
- IRC #g0v.tw on freenode.net

VCS: 
- [Parser Source](https://github.com/g0v/twlyparser)
- [Rawdata](https://github.com/g0v/ly-gazette)

### Regular Expression Rules 定義

the idea is to define a yaml file, so we can share the regex rules for
each different steps. currently, we will have at least 5 steps as below

- doc (source)
- html (doc -> html)
- text (filter useless html code)
- markdown (structured data)
- json 

## example 

```
common:
  conversationline:
    regex: |
      ^([^：]{2,10})：(.*)
    formater:
      - full
      - speaker
      - content
header:
  title:
    regex: |
      立法院第(\S+)屆第(\S+)會期第(\S+?)次(?:臨時會第(\S+)次)?會議紀錄
    formater:
      - full
      - ad
      - session
      - sitting
  chairman:
    regex: |
      主\s*席\s+(.*)$
    formater:
      - full
      - chairman
```
