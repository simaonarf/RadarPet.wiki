## **Vídeo**


## **Sobre**

* Criação da página de login e uma página específica a cada usuário

* Autenticação do usuário (login)

* Autenticação do administrador (login)

* Áreas restritas da aplicação

* Testes das funcionalidades implementadas

Dados do Usuário:

Para os dados de usuários foi criado um populate, neste populate é criado dois usuários, um usuário comum e um administrador.


Para popular o banco de dados execute os seguintes comandos:

```bash
./run db:reset
```
```bash
./run db:populate
```



## **Dados de Login Usuário**
```bash
Login: user@demo.com
```
```bash
Senha: user123
```

## **Dados de Login Administrador**
```bash
Login: admin@demo.com
```
```bash
Senha: admin123
```


## **Testes**

Para rodar os testes digite no terminal:

docker compose run --rm php ./vendor/bin/phpunit tests --color

