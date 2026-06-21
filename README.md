# 🧮 Calculator System — Calculadora Avançada Web

Aplicação **web** de calculadora simples, desenvolvida em **Python (Flask)** no back-end e **HTML, CSS e JavaScript** no front-end. O cálculo da expressão matemática é feito no servidor, e o resultado é retornado para a página via requisição assíncrona (`fetch`).

> Projeto com fins de estudo, focado em integração entre front-end e back-end via API e tratamento de expressões matemáticas em Python.

---

## 🗂️ Sumário

- [Visão Geral](#-visão-geral)
- [Funcionalidades](#-funcionalidades)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Funciona](#-como-funciona)
- [Instalação e Configuração](#-instalação-e-configuração)
- [Executando o Projeto](#-executando-o-projeto)
- [Rotas da Aplicação](#-rotas-da-aplicação)

---

## 🔎 Visão Geral

O **Calculator System** é uma calculadora no estilo das calculadoras de celular, com display e botões numéricos/operadores. O usuário monta a expressão clicando nos botões e, ao pressionar **"="**, o front-end envia essa expressão para o back-end em Flask, que a calcula e devolve o resultado em JSON para ser exibido na tela.

---

## ✨ Funcionalidades

| Botão | Ação |
|---|---|
| **Números (0–9)** e **.** | Adiciona o caractere à expressão exibida no display. |
| **÷ × − +** | Adiciona o operador correspondente à expressão. |
| **%** | Adiciona o símbolo de porcentagem à expressão (ver observação em [Como Funciona](#-como-funciona)). |
| **⌫** | Apaga o último caractere digitado. |
| **C** | Limpa toda a expressão e zera o resultado exibido. |
| **=** | Envia a expressão para o back-end e exibe o resultado calculado (ou uma mensagem de erro). |

---

## 🛠️ Tecnologias Utilizadas

**Back-end**
- Python 3 + [Flask](https://flask.palletsprojects.com/)

**Front-end**
- HTML5 + Jinja2 (renderização da página)
- CSS3 puro (tema escuro)
- JavaScript puro (manipulação do DOM e requisições com `fetch`)

---

## 📁 Estrutura do Projeto

```
Calculator_System-main/
│
├── main.py                    # Aplicação Flask (rota principal e cálculo da expressão)
│
├── static/
│   ├── css/
│   │   └── style.css          # Estilização da calculadora (tema escuro)
│   └── js/
│       └── script.js          # Lógica do front-end (montar expressão e chamar a API)
│
└── templates/
    └── index.html              # Página única com o layout da calculadora
```

---

## ⚙️ Como Funciona

1. No front-end (`script.js`), cada clique em um botão numérico ou operador concatena o valor na variável `expressao` e atualiza o display.
2. Ao clicar em **"="**, a função `calcular()` faz um `POST` para a rota `/calcular`, enviando a expressão digitada no corpo da requisição em formato JSON.
3. No back-end (`main.py`), a rota `/calcular`:
   - Verifica se a expressão contém **apenas caracteres permitidos** (`0123456789+-*/.()`), bloqueando qualquer outro caractere por segurança;
   - Calcula o resultado usando `eval()`;
   - Trata casos de **divisão por zero** e de resultados inválidos (`NaN` ou infinito);
   - Remove o `.0` de resultados que são números inteiros (ex: `6.0` se torna `6`);
   - Retorna o resultado (ou uma mensagem de erro) em JSON.
4. O front-end recebe a resposta e exibe o resultado no display, ou a mensagem de erro correspondente (`"Expressão inválida"` ou `"Divisão por zero"`).

> ⚠️ **Observação:** o botão **%** existe na interface e é adicionado normalmente à expressão pelo front-end, porém o caractere `%` **não está incluído** na lista de caracteres permitidos no back-end (`0123456789+-*/.()`). Isso significa que qualquer expressão contendo `%` será rejeitada pela API com a mensagem `"Expressão inválida"`.

---

## ⚙️ Instalação e Configuração

### 1. Clone ou extraia o projeto

```bash
git clone <url-do-repositorio>
cd Calculator_System-main
```

### 2. Crie um ambiente virtual (recomendado)

```bash
python -m venv venv

# Linux/Mac
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Instale as dependências

```bash
pip install flask
```

---

## ▶️ Executando o Projeto

```bash
python main.py
```

A aplicação roda em modo debug e fica disponível em `http://127.0.0.1:5000/`.

---

## 🌐 Rotas da Aplicação

| Método | Rota | Função | Descrição |
|---|---|---|---|
| `GET` | `/` | `index()` | Renderiza a página principal com a interface da calculadora. |
| `POST` | `/calcular` | `calcular()` | Recebe uma expressão (JSON), valida, calcula e retorna o resultado (ou erro) em JSON. |

---
