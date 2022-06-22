## `/searchProblems`

### 方法

`GET`

### 作用

搜索题目列表，返回公开的题目 ID 和标题。

### 请求参数

- `page`：返回对应页数的结果；
- `pageSize`：返回一页的大小，这个值不能超过 100；
- `name`：搜索以 `name` 的值为子串的所有题目标题（可选）。

### 响应数据结构

返回 `[]ProblemInfo` 数组。

```go
type ProblemInfo struct {
	ID    int64  `json:"id"`
	Title string `json:"title"`
}
```

其中：

- `id`：题目 ID
- `title`：题目标题

## `getProblem`

### 方法

`GET`

### 作用

返回题目 ID 对应的题目信息。

### 请求参数

- `id`：题目 ID

### 响应数据结构

```go
type Statement struct {
	ID          int64    `json:"id"`
	Title       string   `json:"title"`
	Content     string   `json:"content"`
	Resources   string   `json:"resources"`
	Constraints string   `json:"constraints"`
	Input       string   `json:"input"`
	Output      string   `json:"output"`
	Note        string   `json:"note"`
	Checker     string   `json:"checker"`
	Samples     []Sample `json:"samples"`
	TimeLimit   int64    `json:"time_limit"`
	MemoryLimit int64    `json:"memory_limit"`
	Submit      int32    `json:"submit"`
	Accept      int32    `json:"accept"`
}
```

其中：

- `id`：题目 ID
- `title`：题目标题
- `content`：题目描述
- `resources`：题目来源
- `constraints`：题目数据范围及限制
- `input`：输入格式
- `output`：输出格式
- `note`：注意事项
- `checker`：使用的检查器，值有两种：`wcmp` 和 `spj`
- `samples`：样例，`Sample` 结构的说明见后文
- `time_limit`：时间限制，单位为毫秒（ms）
- `memory_limit`：空间限制，单位为兆字节（MiB）
- `submit`：提交次数
- `accept`：通过次数

`Sample` 结构如下：

```go
type Sample struct {
	SampleInput  string `json:"sample_input"`
	SampleOutput string `json:"sample_output"`
}
```

其中：

- `sample_input`：样例输入
- `sample_output`：样例输出

## `/submit`

### 方法

`POST`

### 作用

提交代码以请求测评。

### 请求数据结构

```go
type Submission struct {
	ProblemID int64           `json:"problem_id"`
	Language  config.Language `json:"lang"`
	Code      string          `json:"code"`
}
```

其中：

- `problem_id`：题目 ID
- `lang`：提交语言，值均为一整数，对应如下：
  - `0`：C
  - `1`：C++
  - `2`：Java
  - `3`：Python3
- `code`：提交的代码

### 响应结构

只有一个字符串，为提交 ID。

这个 ID 并不是一个整数，而是系统分配的 UUID。

## `/status`

### 方法

`GET`

### 作用

查询某个提交的提交状态。

### 请求参数

- `submission_id`：提交 ID

### 响应数据结构

```go
type Result struct {
	Verdict    string `json:"verdict"`
	Message    string `json:"msg"`
	TimeUsed   int64  `json:"time_used"`
	MemoryUsed int64  `json:"mem_used"`
}
```

其中：

- `verdict`：目前测评状态，状态中以 `%d` 为一个整数的占位符：
  - `Compiling`：测评任务已进入队列，正在等待编译
  - `Compile Error`：编译错误
  - `Runtime Error on test case %d`：运行时错误，含义较广，需结合 `msg` 进行判断
  - `Internal Error`：内部错误
  - `Running on test case %d`：正在测评
  - `Wrong on test case %d`：答案错误
  - `Accepted`：答案正确
- `msg`：错误信息：
  - `Compiling`：该状态下无错误信息
  - `Compile Error`：为具体错误信息
  - `Runtime Error`：具体可能包含
    - `time limit exceeded`：超出时间限制
    - `out of memory`：空间超限或溢出
    - 或其他提示信息
  - `Internal Error`：错误信息总为 `Something wrong with cdoj-vjudge T_T`
  - `Running`：无错误信息
  - `Wrong`：错误信息为该测试点检查器的提示信息
  - `Accepted`：无错误信息
- `time_used`：
  - 若提交状态为 `Accepted`，则时间为耗时最高测试点用时的纳秒（ns）数
  - 若提交状态为 `Wrong` 或者 `Runtime Error`，则时间为该测试点所用时的纳秒（ns）数
  - 其他状态此字段为 `0`
- `mem_used`：
  - 若提交状态为 `Accepted`，则空间为占空间最高测试点所占空间的千字节（KiB）数
  - 若提交状态为 `Wrong` 或者 `Runtime Error`，则空间为该测试点所占空间的千字节（KiB）数
  - 其他状态此字段为 `0`

实际上，`data` 中存储的是这个结构序列化后的字符串。

