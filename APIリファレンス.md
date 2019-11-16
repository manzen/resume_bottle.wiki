## Resume upload API

### Description
履歴書の画像をアップロードするAPIです。

### Method

POST

### URL

`http://localhost:3000/api/upload`

### paramater

```
{
  "email": "example@gmail.com",
  "resume": "base64 encoded text"
}
```

## Is sent API

### Description

アップロード済みかどうかを判定するAPIです。

### Method

GET

### URL

`http://localhost:3000/api/is_sent?email="example@gmail.com"`