# Desafio AutoU - Implementação com Frontend Customizado (Flask + HTML/CSS/JS)

**Status: Prova de Conceito - Funcional Localmente**

---

> ### ❗ Aviso Importante
>
> **Esta versão do projeto, com frontend customizado, não possui um link de deploy funcional.**
>
> Durante o desenvolvimento, foi constatado que as pesadas bibliotecas de IA (`torch` e `transformers`) necessárias para o backend excedem os limites de **memória RAM** (no Render.com) e de **tamanho de pacote** (na Vercel) disponíveis nos planos gratuitos das principais plataformas PaaS.
>
> Para garantir a entrega de uma aplicação funcional e demonstrar a resolução do problema de ponta a ponta, o projeto foi reimplementado em uma arquitetura mais adequada para cargas de trabalho de IA. A versão funcional está hospedada na plataforma Hugging Face Spaces.
>
> ### **➡️ Link para a Aplicação Funcional (Deploy Principal):**
> ### [https://huggingface.co/spaces/DiegoVitor/autou-classificador-emails](https://huggingface.co/spaces/DiegoVitor/autou-classificador-emails)

---

## 🎯 Objetivo Deste Repositório

O propósito deste repositório é servir como um **showcase das minhas habilidades de frontend**, atendendo ao "Pro-tip" do desafio que incentivava a criação de uma interface com elementos visuais bem pensados e uma experiência de usuário encantadora.

A interface foi construída do zero utilizando **HTML5, CSS3 e JavaScript puro**, com foco em uma experiência de usuário limpa, responsiva e agradável, comunicando-se com o backend Flask através da Fetch API.

## 🛠️ Tecnologias Utilizadas

-   **Backend:** Python, Flask
-   **Servidor WSGI:** Gunicorn
-   **Frontend:** HTML5, CSS3, JavaScript (Fetch API)
-   **Modelo de IA:** `valhalla/distilbart-mnli-12-3` (via Hugging Face Transformers)

## 🚀 Como Executar Localmente

Para testar esta interface e sua funcionalidade, siga os passos abaixo:

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/diegovitorportella/autou-desafio-frontend-flask.git](https://github.com/diegovitorportella/autou-desafio-frontend-flask.git)
    cd autou-desafio-frontend-flask
    ```

2.  **Crie e ative um ambiente virtual:**
    ```bash
    # No Windows
    python -m venv venv
    venv\Scripts\activate

    # No Mac/Linux
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Instale as dependências:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Execute a aplicação Flask:**
    ```bash
    python api/index.py
    ```

5.  Abra seu navegador e acesse a URL local que aparecerá no terminal: `http://127.0.0.1:5000`.

---

## 👨‍💻 Autor

Desenvolvido por **Diego Vitor Portella**.

