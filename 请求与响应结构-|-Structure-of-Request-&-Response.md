## 请求 | Request

具体格式需参照 API 内定义。  
The specific formats need to refer to the definition in the API Part.

请求所有接口，都需要用 HTTP Basic Auth 格式进行身份验证。具体来说，需要在 HTTP 请求头中加入  
Requests to all interfaces require authentication in HTTP Basic Auth format. Specifically, the HTTP request header needs to include

```plain
Authorization: Basic <token>
```

其中，`<token>` 是 `<username>:<password>` 格式字符串的 Base64 编码后的值。  
where `<token>` is the Base64-encoded value of the `<username>:<password>` format string.

## 响应 | Response

``` go
type Respond struct {
	Code  int             `json:"code"`
	Msg   string          `json:"msg"`
	Data  []interface{}{} `json:"data"`
	Total *int            `json:"total",omitempty`
}
```

其中：
- `code`：请求状态码，参考「错误码 | Error Code」一节  
  `code`: Request status code. Refer to Section「错误码 | Error Code」
- `msg`：响应信息，若请求状态码为 `0`，则为 `success`，否则为失败原因  
  `msg`: Response message. If the request status code is `0`, the message is `success`. Otherwise, the message is the error message
- `data`：如果响应成功，则包含响应数据段，否则无此字段  
  `data`: If the request responds successfully, it contains the data requests. Otherwise, the field is omitted
- `total`：包含响应数据段中数据组数，只有响应成功的情况下可能包含  
  `total`: It contains the number of elements in `data`. Only some successful responses will contain this field

## 错误码 | Error Code
- `0`：请求成功 / Respond successfully
- `1000`：内部错误 / Internal server error
- `1001`：请求中信息有误 / Wrong info in the request
