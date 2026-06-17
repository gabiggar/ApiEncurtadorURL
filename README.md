# API Em Go - Encurtador de URLs

Uma API simples para encurtar URLs construída com Go e [Chi](https://github.com/go-chi/chi), um router HTTP de alto desempenho.

## 📋 Sobre

Este projeto é uma API REST que permite encurtar URLs longas em códigos curtos (8 caracteres aleatórios). Quando você acessa um código encurtado, a API redireciona para a URL original.

## 🚀 Funcionalidades

- **Encurtar URLs**: Envie uma URL e receba um código curto único
- **Redirecionar**: Acesse uma URL encurtada e seja redirecionado automaticamente
- **Validação**: Valida URLs antes de encurtá-las
- **Logging**: Logs automáticos de requisições e recuperação de panics
- **Timeouts configurados**: Timeouts para leitura, escrita e conexões ociosas

## 🔧 Tecnologias

- **Go** 1.25.0
- **Chi** v5.3.0 - Router HTTP com middleware
- **Standard Library** - Apenas bibliotecas padrão do Go

## 📦 Requisitos

- Go 1.25.0 ou superior

## ⚙️ Instalação

1. Clone o repositório:
```bash
git clone https://github.com/gabiggar/ApiEncurtadorURL.git
cd ApiEncurtadorURL
```

2. Instale as dependências:
```bash
go mod download
```

## 🏃 Executando

```bash
go run .
```

A API será iniciada em `http://localhost:8080`

## 📚 Endpoints

### POST /api/shorten
Encurta uma URL

**Request:**
```bash
curl -X POST http://localhost:8080/api/shorten \
  -H "Content-Type: application/json" \
  -d '{"url":"https://www.exemplo.com/pagina-muito-longa"}'
```

**Response (201 Created):**
```json
{
  "data": "aB3Xy8pQ"
}
```

**Errors:**
- `400 Bad Request` - URL inválida ou corpo da requisição inválido

### GET /{code}
Redireciona para a URL encurtada

**Request:**
```bash
curl -L http://localhost:8080/aB3Xy8pQ
```

**Response:** Redireciona (308 Permanent Redirect) para a URL original

**Errors:**
- `404 Not Found` - Código não encontrado

## 🏗️ Estrutura do Projeto

```
.
├── go.mod              # Definição do módulo e dependências
├── main.go             # Ponto de entrada da aplicação
├── api/
│   └── api.go          # Handlers e lógica da API
└── README.md           # Este arquivo
```

## 📝 Como Funciona

1. **Receber URL**: A API recebe uma URL via JSON no endpoint `/api/shorten`
2. **Validar**: Valida se a URL é válida usando `url.Parse()`
3. **Gerar Código**: Gera um código aleatório de 8 caracteres
4. **Armazenar**: Armazena o mapeamento código → URL em um mapa em memória
5. **Redirecionar**: Quando acessado, redireciona para a URL original

## 📌 Notas Importantes

- As URLs são armazenadas em memória, portanto serão perdidas quando a aplicação for reiniciada
- Não há limite de URLs que podem ser encurtadas (limitado apenas pela memória disponível)
- Códigos são gerados aleatoriamente, portanto há uma pequena possibilidade (muito improvável) de colisão