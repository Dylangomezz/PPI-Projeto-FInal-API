# 🎬 API ADA — Back-end do Painel Ada

Camada de back-end e API REST do repositório acadêmico e vitrine institucional **Painel Ada**, desenvolvida para fornecer dados estruturados de projetos audiovisuais, fichas técnicas, direção, galerias de imagens e participações em eventos e festivais para a aplicação front-end em Next.js.

---

## 🔗 Links Oficiais e Ambientes

| Recurso | URL |
| :--- | :--- |
| **API REST (Produção - Render)** | https://ada-api-h0dz.onrender.com |
| **Documentação Swagger UI** | https://ada-api-h0dz.onrender.com/api/docs/swagger/ |
| **Documentação Redoc** | https://ada-api-h0dz.onrender.com/api/docs/redoc/ |
| **Esquema OpenAPI (JSON)** | https://ada-api-h0dz.onrender.com/api/schema/ |
| **Front-end Consumidor (Vercel)** | https://ada-next-sand.vercel.app/ |
| **Painel Administrativo** | https://ada-api-h0dz.onrender.com/admin/ |

---

## 🛠️ Tecnologias Utilizadas

* **Linguagem e Framework:** Python 3.12+ e Django
* **API REST:** Django REST Framework (DRF)
* **Documentação Interativa:** `drf-spectacular` (OpenAPI 3.0 / Swagger / Redoc)
* **Interface Administrativa:** Django Admin estilizado com `django-jazzmin`
* **Banco de Dados:** PostgreSQL (Produção) e SQLite3 (Desenvolvimento Local)
* **Deploy e Infraestrutura:** Gunicorn, WhiteNoise, `django-cors-headers` e Render

---

## 🏗️ Arquitetura e Estrutura do Projeto

O sistema segue uma arquitetura em camadas baseada no padrão MVT do Django adaptado para serviços REST, organizando-se em dois pacotes principais:

```text
ada-api/
├── ada_api/             # Configurações globais (settings.py), roteamento raiz (urls.py) e WSGI
├── painel_ada/          # Aplicação de domínio (models.py, views.py, serializers.py, urls.py, tests.py)
├── build.sh             # Script de build para implantação na plataforma Render
├── render.yaml          # Especificação de infraestrutura (Blueprint) no Render
└── requirements.txt     # Dependências do projeto
```

### Regras de Domínio e Segurança
* **Gestão de Conteúdo:** Operações de criação, edição e exclusão de registros (`Projeto`, `Colaborador`, `Evento`, `ImagemProjeto`, etc.) são realizadas exclusivamente via painel `/admin/` (autenticação por sessão com privilégio `is_staff`).
* **Privacidade de Projetos:** A API pública aplica o filtro `ind_privado=False` em todas as consultas, garantindo que projetos marcados como privados não sejam expostos.
* **Acesso Público:** Os endpoints de leitura operam de forma anônima (`AllowAny`), sem exigência de Token/JWT.

---

## 📡 Endpoints da API

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `GET` | `/api/projetos/` | Lista todos os projetos públicos (`ind_privado=False`). |
| `GET` | `/api/projeto/{id_projeto}/` | Retorna os detalhes de um projeto específico por ID. |
| `GET` | `/api/projeto/{id_projeto}/ficha-tecnica/` | Lista os colaboradores e suas respectivas funções no projeto. |
| `GET` | `/api/projeto/{id_projeto}/direcao/` | Retorna os dados da direção (nome, biografia e fotografia). |
| `GET` | `/api/projetos-estado/` | Agrupa os projetos públicos por estágio de produção. |
| `GET` | `/api/projeto/{id_projeto}/imagens/` | Lista a galeria de imagens vinculadas ao projeto. |
| `GET` | `/api/projeto/{id_projeto}/eventos/` | Lista as participações do projeto em eventos e festivais. |
| `POST` | `/api/enviar-email/` | Recebe mensagens do formulário de contato (`name`, `email`, `message`). |

---

## 🚀 Como Executar Localmente

### 1. Clonar o repositório
```bash
git clone [https://github.com/Mateusbarrense/ada-api.git](https://github.com/Mateusbarrense/ada-api.git)
cd ada-api
```

### 2. Criar e ativar o ambiente virtual
```bash
# Linux/macOS
python3 -m venv .venv
source .venv/bin/activate

# Windows
python -m venv .venv
.venv\Scripts\activate
```

### 3. Instalar as dependências
```bash
pip install -r requirements.txt
```

### 4. Configurar variáveis de ambiente
Por padrão, o ambiente local utiliza `DJANGO_DEBUG=True` e banco de dados **SQLite3**. Caso queira customizar variáveis (como configurações de e-mail SMTP), crie um arquivo `.env` na raiz do projeto com base nas configurações de `ada_api/settings.py`:

```env
DJANGO_DEBUG=True
DJANGO_SECRET_KEY=sua-chave-secreta-local
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1
CORS_ALLOWED_ORIGINS=http://localhost:3000

# Opcional (para testes de envio de e-mail)
EMAIL_HOST=smtp.exemplo.com
EMAIL_PORT=587
EMAIL_HOST_USER=seu-email@exemplo.com
EMAIL_HOST_PASSWORD=sua-senha
```

### 5. Executar migrações e criar superusuário
```bash
python manage.py migrate
python manage.py createsuperuser
```

### 6. Iniciar o servidor de desenvolvimento
```bash
python manage.py runserver
```
A aplicação estará acessível em `http://127.0.0.1:8000/` e o painel administrativo em `http://127.0.0.1:8000/admin/`.

---

## 🧪 Testes Automatizados

Para executar a suíte de testes unitários (validação de estáticos do Jazzmin, renderização do painel administrativo e comportamento do endpoint de e-mail):

```bash
python manage.py test
```

---

## 🗺️ Roadmap e Melhorias Futuras

* [ ] Implementar endpoints REST de escrita (`POST`, `PUT`, `PATCH`, `DELETE`) protegidos por autenticação via Token/JWT.
* [ ] Ativar a validação `EnviarEmailSerializer.is_valid()` na view `enviar_email` e sanitizar respostas de erro `HTTP 500`.
* [ ] Configurar credenciais SMTP em produção no Render para habilitar o envio real de mensagens de contato.
* [ ] Harmonizar o campo `fotografia` / `imagem` no esquema OpenAPI do endpoint `/direcao/` e documentar retornos `HTTP 404`.
* [ ] Atualizar a configuração `dark_mode_theme` para `default_theme_mode` no tema Jazzmin.

---

## 👥 Autores e Contexto Acadêmico

Projeto desenvolvido como requisito da disciplina de **Programação para Internet** do curso de **Tecnologia em Sistemas para Internet** — **Instituto Federal de Brasília (IFB) - Campus Brasília** (2026/2).

* **Dylan Gomes Felix**
* **Mateus Barrense dos Santos**
* **Orientação:** Prof. Dr. Fábio Henrique M. Oliveira
