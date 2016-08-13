Welcome to the Server-Broker wiki!

# 接口文档

## 登录接口
### 输入
Data{
mobile：手机号
passwd：密码
}
### 输出
{
code：返回码
message：返回信息
data:
   {
      id:用户id
      mobile：登录用的手机号
      passwd：登录用的密码
      nickName：用户的昵称
   }
}
### 示例
input示例
`{
<pre>"data": {</pre>
<pre>"mobile": "13240128396",</pre>
<pre>"passwd": "123456"</pre>
    }
}`

output示例
<code>{
    "code": "12",
    "message": "登录成功",
    "data": {
        "id": "1",
        "mobile": "13240128396",
        "passwd": "123456",
        "nickName": "gyh"
    }
}</code>
## 注册接口
### 输入
### 输出
### 示例
## 获取客户信息接口
### 输入
### 输出
### 示例
## 同步客户本地操作接口
### 输入
### 输出
### 示例