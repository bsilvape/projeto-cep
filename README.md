# projeto-cep

API REST em Java que consulta endereços a partir de um CEP, consumindo o serviço público **[ViaCEP](https://viacep.com.br/)** via **Spring Cloud OpenFeign**.

## 🧰 Stack

- Java 11
- Spring Boot 2.6
- Spring Cloud OpenFeign (cliente HTTP declarativo)
- Maven

## 🏗️ Arquitetura

Projeto em camadas, com o consumo da API externa isolado em um Feign Client:

```
controller/  → ViaCepController   (expõe o endpoint REST)
service/     → ViaCepService      (@FeignClient para o ViaCEP)
model/       → ViaCepModel        (representação do endereço)
```

## ▶️ Como rodar

```bash
mvn spring-boot:run
# ou
mvn clean package && java -jar target/*.jar
```

A aplicação sobe em `http://localhost:8080`.

## 📍 Endpoint

| Método | Rota          | Descrição                          |
|--------|---------------|------------------------------------|
| GET    | `/{cep}`      | Retorna o endereço do CEP informado |

Exemplo:

```bash
curl http://localhost:8080/50030230
```

## 💡 Objetivo

Exemplo prático de **integração com API externa** usando OpenFeign, evitando o boilerplate de `RestTemplate` e mantendo o cliente HTTP declarativo e testável.
