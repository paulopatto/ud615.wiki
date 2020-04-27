### Nesse projeto temos dois aplicativos "App":

> Watch: [Build and Interact with Monolith](https://youtu.be/_yQ9t9rGT4U)

- monolith: Monolito que combina app e autenticação
- hello & auth: Que são serviços.


### Executando o Monolith

Dentro da pasta app/ crie a pasta bin/ e execute:

```bash
go build ./bin/monolith ./monolith
sudo ./bin/monolith -http 0.0.0.0:10080
```

Uma vez podemos testar os endpoints com curl:

```bash
curl http://localhost:10080

# => {"message":"Hello"}


curl http://localhost:10080/secure

# => HTTP/1.1 401 Unauthorized
# => 
# => authorization failed
```

Para gerar o token JWT podemos usar:

```bash
curl http://localhost:10080/login -u user

# => Enter host password for user 'user': [password]
# => {"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJleHAiOjE1ODgyMDY4NTUsImlhdCI6MTU4Nzk0NzY1NSwiaXNzIjoiYXV0aC5zZXJ2aWNlIiwic3ViIjoidXNlciJ9.zGssiEci-uHyVSgI_fSphFibujO16c8G7091K5axe3o"}
```

Ai podemos acessar GET /secure passando um Header de `Autorization:

```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJlbWFpbCI6InVzZXJAZXhhbXBsZS5jb20iLCJleHAiOjE1ODgyMDY4NTUsImlhdCI6MTU4Nzk0NzY1NSwiaXNzIjoiYXV0aC5zZXJ2aWNlIiwic3ViIjoidXNlciJ9.zGssiEci-uHyVSgI_fSphFibujO16c8G7091K5axe3o" http://127.0.0.1:10080/secure
```


#### Exemplo de LOG

```log
[::1]:57374 - - [Sun, 26 Apr 2020 21:29:20 -03] "GET / HTTP/1.1" curl/7.66.0
[::1]:57384 - - [Sun, 26 Apr 2020 21:29:54 -03] "GET /secure HTTP/1.1" curl/7.66.0
[::1]:57398 - - [Sun, 26 Apr 2020 21:31:38 -03] "GET /secure HTTP/1.1" curl/7.66.0
[::1]:57422 - - [Sun, 26 Apr 2020 21:34:00 -03] "GET /login HTTP/1.1" curl/7.66.0
[::1]:57424 - - [Sun, 26 Apr 2020 21:34:15 -03] "GET /login HTTP/1.1" curl/7.66.0
127.0.0.1:36228 - - [Sun, 26 Apr 2020 21:39:44 -03] "GET /secure HTTP/1.1" curl/7.66.0
127.0.0.1:36232 - - [Sun, 26 Apr 2020 21:40:15 -03] "GET /secure HTTP/1.1" curl/7.66.0
[::1]:57456 - - [Sun, 26 Apr 2020 21:40:22 -03] "GET /secure HTTP/1.1" curl/7.66.0
[::1]:36004 - - [Sun, 26 Apr 2020 21:40:41 -03] "GET / HTTP/1.1" curl/7.66.0
127.0.0.1:49022 - - [Sun, 26 Apr 2020 21:40:58 -03] "GET / HTTP/1.1" curl/7.66.0
127.0.0.1:49024 - - [Sun, 26 Apr 2020 21:41:12 -03] "GET /healthcheck HTTP/1.1" curl/7.66.0
```