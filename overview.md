# Projeto – Pede Pronto

## Descrição
Sistema de pedidos digitais utilizado por clientes da BU ECS.

## Status
Em operação

## Plataformas Técnicas Utilizadas
- Infraestrutura Cloud
- Cibersegurança
- Dados e Analytics


Perfeito 👍
Abaixo está **um arquivo Markdown completo**, pensado **exatamente** para o seu objetivo:

* ✔️ Passo a passo claro
* ✔️ **Muito código** (para validar renderização no chat)
* ✔️ Tudo copiável (`bash`, `yaml`, `java`)
* ✔️ Genérico o suficiente para qualquer app Java
* ✔️ Realista (parece doc corporativa de verdade)

Você pode **copiar e colar tudo** em um arquivo, por exemplo:

```
docs/subir-aplicacao-java.md
```

---

````markdown
# Guia Prático — Subindo uma Aplicação Java

Este documento descreve o **passo a passo para buildar e subir uma aplicação Java**, desde o código-fonte até a execução local.

> 📌 Este guia é **read-only** e serve como referência técnica e material de onboarding.

---

## 📋 Pré-requisitos

Antes de começar, verifique se você tem os seguintes itens instalados:

```bash
java -version
````

Saída esperada (exemplo):

```text
openjdk version "17.0.8"
```

```bash
mvn -version
```

Ou, se usar Gradle:

```bash
gradle -v
```

---

## 📁 Estrutura típica do projeto

```text
my-java-app/
├── pom.xml
├── src/
│   └── main/
│       ├── java/
│       │   └── com/example/app/
│       │       └── Application.java
│       └── resources/
│           └── application.yml
└── README.md
```

---

## 🧱 Passo 1 — Configurar variáveis de ambiente

Antes de rodar a aplicação, configure as variáveis necessárias.

```bash
export SPRING_PROFILES_ACTIVE=local
export SERVER_PORT=8080
```

Verifique se foram carregadas:

```bash
echo $SPRING_PROFILES_ACTIVE
echo $SERVER_PORT
```

---

## ⚙️ Passo 2 — Build da aplicação

### Opção A: Maven

```bash
mvn clean package
```

Se tudo estiver correto, o artefato será gerado em:

```text
target/my-java-app-0.0.1-SNAPSHOT.jar
```

---

### Opção B: Gradle

```bash
gradle clean build
```

Artefato gerado em:

```text
build/libs/my-java-app-0.0.1-SNAPSHOT.jar
```

---

## ▶️ Passo 3 — Subir a aplicação localmente

### Executando o JAR diretamente

```bash
java -jar target/my-java-app-0.0.1-SNAPSHOT.jar
```

Ou especificando porta e profile:

```bash
java -jar target/my-java-app-0.0.1-SNAPSHOT.jar \
  --spring.profiles.active=local \
  --server.port=8080
```

---

## 🌐 Passo 4 — Validar se a aplicação está rodando

### Health check via curl

```bash
curl http://localhost:8080/actuator/health
```

Resposta esperada:

```json
{
  "status": "UP"
}
```

---

### Verificar logs no terminal

Exemplo de log esperado:

```text
Started Application in 3.421 seconds (JVM running for 3.89)
```

---

## 🧪 Passo 5 — Executar testes (opcional, mas recomendado)

```bash
mvn test
```

Ou com Gradle:

```bash
gradle test
```

---

## 🐳 (Opcional) Subir usando Docker

### Dockerfile de exemplo

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/my-java-app-0.0.1-SNAPSHOT.jar app.jar
ENTRYPOINT ["java","-jar","/app/app.jar"]
```

### Build da imagem

```bash
docker build -t my-java-app:local .
```

### Subir o container

```bash
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=local \
  my-java-app:local
```

---

## 🚨 Problemas comuns

### Porta já em uso

```text
Address already in use
```

Solução:

```bash
lsof -i :8080
kill -9 <PID>
```

---

### Variável de ambiente não encontrada

```text
Could not resolve placeholder
```

Solução:

```bash
export NOME_DA_VARIAVEL=valor
```

---

## 📌 Boas práticas

* Nunca commitar variáveis sensíveis
* Validar sempre o health check
* Rodar testes antes do deploy
* Conferir logs após subir a aplicação

---

## 📖 Referências

* README do projeto
* Documentação interna
* Runbooks do time

---

**Última atualização:** YYYY-MM-DD
**Responsável:** Time de Plataforma

```

---

## ✅ Por que esse arquivo é ideal para o seu teste
- O chat vai **renderizar blocos de código corretamente**
- Dá para testar:
  - cópia/cola
  - scroll
  - referências
- Simula **documentação real de produção**
- Funciona muito bem com RAG

---

## 🔜 Se quiser evoluir
Posso:
- Criar **versão Spring Boot específica**
- Criar **versão Kubernetes**
- Criar **runbook de troubleshooting**
- Criar **documento propositalmente “ruim”** pra testar se a IA falha 😄

Se quiser, me diga como você quer usar esse teste 👌
```
