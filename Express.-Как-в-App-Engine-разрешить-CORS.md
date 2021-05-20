Надо в файле app.yaml прописать 

handlers:
- url: /.*
  static_dir: /.*
  http_headers:
    Access-Control-Allow-Origin: '*'

http://joxi.ru/gmvdabWHddQLyA