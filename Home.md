{| {{table}}
| align="center" style="background:#f0f0f0;"|'''Url'''
| align="center" style="background:#f0f0f0;"|'''Description'''
| align="center" style="background:#f0f0f0;"|'''Parameters'''
| align="center" style="background:#f0f0f0;"|'''Success Response'''
| align="center" style="background:#f0f0f0;"|'''Failure Response'''
|-
| /users.json [POST] ||sign up new user||{each parameter is nil}||{success :false}||"""email"": [
|-
|       ""can't be blank""
|-
|     ],
|-
|     ""phone"": [
|-
|       ""can't be blank"",
|-
|       ""is already taken"",
|-
|       ""is too short (minimum is 10 characters)""
|-
|     ],
|-
|     ""password"": [
|-
|       ""can't be blank""
|-
|     ],
|-
|     ""name"": [
|-
|       ""can't be blank""
|-
|     ],
|-
|     ""birthdate"": [
|-
|       ""can't be blank""
|-
|     ]"
|-
| ||||user[name]=nil||||
|-
| ||||user[email]=nil||||
|-
| ||||user[password]=nil||||
|-
| ||||user[phone]= nil||||
|-
| ||||user[birthdate]= nil||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||{email is not unique}||{success :false}||
|-
| ||||user[name]=shruti||||"""email"": [
|-
|       ""is already taken""
|-
|     ],"
|-
| ||||user[email]=s@gmail.com||||
|-
| ||||user[password]=shrutibhnj||||
|-
| ||||user[phone]= 7687656723||||
|-
| ||||user[birthdate]= 20-10-1988||||
|-
| ||||||||
|-
| ||||{phone is not unique}||{success :false}||
|-
| ||||user[name]=shruti||||"""phone"": [
|-
|       ""is already taken""]"
|-
| ||||user[email]=sh@gmail.com||||
|-
| ||||user[password]=shrutibhnj||||
|-
| ||||user[phone]= 7687656723||||
|-
| ||||user[birthdate]= 20-10-1988||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||{random data}||{success :false}||
|-
| ||||user[name]=uyushruti76875||||"""errors"": {
|-
|     ""email"": [
|-
|       ""is invalid""
|-
|     ]
|-
|   }"
|-
| ||||user[email]=32!@gmail.com||||
|-
| ||||user[password]=shruti||||
|-
| ||||user[phone]= 7687656723||||
|-
| ||||user[birthdate]= 20-10-1988||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||{correct parameters}||"{
|-
|   ""_id"": {
|-
|     ""$oid"": ""565d6b2a875b7f04d0000001""
|-
|   },
|-
|   ""phone"": ""7687656723"",
|-
|   ""address"": null,
|-
|   ""summary"": null,
|-
|   ""created_at"": ""2015-12-01T09:40:58.084Z"",
|-
|   ""title"": null,
|-
|   ""email"": ""shruti@gmail.com"",
|-
|   ""birthdate"": ""1988-10-20"",
|-
|   ""updated_at"": ""2015-12-01T09:40:58.129Z"",
|-
|   ""name"": ""shruti2016""
|-
| }"||{error :false}
|-
| ||||user[name]=shruti2016||||
|-
| ||||user[email]=shruti@gmail.com||||
|-
| ||||user[password]=shrutibhnj||||
|-
| ||||user[phone]= 7687656723||||
|-
| ||||user[birthdate]= 20-10-1988||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||{password_confirmations doesn't match with the password}||||
|-
| ||||||{success :false}||"""password_confirmation"": [
|-
|       ""doesn't match Password""
|-
|     ]"
|-
| ||||user[name]=shruti2016||||
|-
| ||||user[email]=shruti@gmail.com||||
|-
| ||||user[password]=shrutibhnj||||
|-
| ||||user[phone]= 7687656723||||
|-
| ||||user[birthdate]= 20-10-1988||||
|-
| ||||user[password]=shruti||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| /users/sign_in.json[POST]||sign_in user||{parameters are correct}||||{error :false}
|-
| ||||user[email]=shruti@gmail.com||"{
|-
|   ""_id"": {
|-
|     ""$oid"": ""565d7eba875b7f08a7000000""
|-
|   },
|-
|   ""phone"": ""+91 12123454523"",
|-
|   ""address"": null,
|-
|   ""summary"": null,
|-
|   ""created_at"": ""2015-12-01T11:04:26.224Z"",
|-
|   ""title"": null,
|-
|   ""email"": ""q@gmail.com"",
|-
|   ""birthdate"": ""1234-01-21"",
|-
|   ""updated_at"": ""2015-12-01T11:07:55.354Z"",
|-
|   ""auth_token"": ""eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzUxMiJ9.eyJ1c2VyX2lkIjp7IiRvaWQiOiI1NjVkN2ViYTg3NWI3ZjA4YTcwMDAwMDAifSwiZXhwIjoxNDQ5MDU4NjE5fQ.jUS8GCFP9yFVO1MDhn5YayZGmEc2-W1SxtcT5dcV6FjRyKoCXQhYy_5x_nC59p5Zn4bdHuYFqCPD98n-CtGZag"",
|-
|   ""name"": ""shruti""
|-
| }"||
|-
| ||||user[password]=shrutibhnj||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||{parameters are not given}||{success :false}||"{
|-
|   ""error"": ""You need to sign in or sign up before continuing.""
|-
| }"
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||||||
|-
| ||||{email not exists}||{success :false}||"{
|-
|   ""error"": ""Invalid email or password.""
|-
| }"
|-
| ||||user[email]=asn@gmail.com||||
|-
| ||||user[password]= shrutibhnj||||
|-
| ||||||||
|-
| /users.json [PATCH] ||update user account||{Auth token is not given}||{success :false}||Completed 401 Unauthorized {console}
|-
| ||||{parameters are correct}||{success :false}||{error :false}
|-
| ||||||||
|-
| /dashboards/hello.json[GET]||print hello||{Auth token is not given}||{success :false}||Completed 401 Unauthorized {console}
|-
| ||||||||
|-
| ||||{Auth token is  given}||hello||{error :false}
|-
| ||||||||
|-
| ||||||||
|-
| /users/sign_out.json[Delete]||User sign_out ||{Auth token is not given}||Completed 204 No Content {console}||{error :false}
|-
| 
|}