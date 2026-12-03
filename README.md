# CitaDelas

![Logo CitaDelas](https://github.com/user-attachments/assets/5ddf6155-3bf1-4349-af35-128b52c9bcb7)

CitaDelas ajuda pesquisadores a encontrar referências científicas relacionadas a um manuscrito e a ampliar a presença de mulheres na bibliografia. A aplicação recebe um arquivo PDF ou TXT, identifica o tema da pesquisa, consulta trabalhos acadêmicos e apresenta recomendações para avaliação do usuário.

## Funcionalidades

- Envio de artigos em PDF ou TXT.
- Extração de texto de PDFs e arquivos de texto.
- Identificação do objetivo, da área, do resumo, dos tópicos e das referências já citadas.
- Busca de trabalhos acadêmicos na OpenAlex.
- Remoção de duplicatas e de referências que já aparecem no manuscrito.
- Estimativa da composição de gênero da autoria a partir dos nomes.
- Avaliação de similaridade, importância, atualidade e número de citações.
- Interface para consultar e comparar recomendações.
- Cadastro, login e autenticação com Google.
- Área administrativa e comunicação com Flask-SocketIO.

## Como são feitas as recomendações

1. O sistema extrai o texto do arquivo enviado.
2. O Gemini analisa o manuscrito e organiza seu contexto em dados estruturados.
3. A OpenAlex é consultada com os tópicos e as palavras-chave identificados.
4. Referências já citadas e resultados duplicados são removidos.
5. O Demografix estima a composição de gênero da autoria dos artigos candidatos.
6. Os candidatos são avaliados e organizados para exibição.

A seleção atual usa um limite de 25% para autoria feminina e uma lista de fallback quando a busca principal não encontra candidatos suficientes. A estimativa de gênero é probabilística e baseada em nomes; ela não confirma a identidade de uma pessoa.

## Tecnologias

- Python 3.12
- Flask, Jinja2 e Flask-SocketIO
- SQLAlchemy e Pydantic
- Google Gemini
- OpenAlex
- Demografix
- PyPDF
- PostgreSQL e Redis
- Docker Compose

## Estrutura

```text
myapp/
  models/        Modelos de dados
  repositories/  Acesso e persistência de dados
  routes/        Páginas e ações da aplicação
  services/      Lógica de negócio e integrações
  setup/         Inicialização e configuração
  sockets/       Eventos em tempo real
  static/        JavaScript e estilos
  templates/     Templates Jinja2
  utils/         Utilitários e validações
```

As rotas são carregadas automaticamente. A pasta de acesso define a autorização: `public` é aberta, `common` exige login e `admin` exige uma sessão administrativa. Os modelos em `myapp/models/` são carregados na inicialização.

## Executar localmente

Recomendado: Python 3.12.

Crie e ative um ambiente virtual no PowerShell:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

Instale as dependências:

```powershell
python -m pip install -r requirements.txt
```

Crie o arquivo local de configuração:

```powershell
Copy-Item .env.example .env
```

Configure no `.env` as credenciais necessárias:

```text
GEMINI_API_KEY=sua_chave
GEMINI_MODEL=nome_do_modelo
DEMOGRAFIX_API_KEY=sua_chave
```

O SQLite é usado por padrão. Inicie o servidor:

```powershell
.venv\Scripts\python.exe app.py
```

Abra `http://localhost:5000` no navegador.

Não publique o arquivo `.env` nem compartilhe chaves de API. O texto extraído do manuscrito é enviado ao Gemini para análise. Envie apenas documentos que você tem autorização para processar dessa forma.

## Executar com Docker Compose

Com Docker Desktop instalado e o arquivo `.env` criado:

```powershell
docker compose up
```

O Compose inicia a aplicação, PostgreSQL e Redis. A aplicação fica disponível em `http://localhost:5000`. Para encerrar:

```powershell
docker compose down
```

## Endpoints principais

- `GET /`: página inicial e envio do artigo.
- `POST /pdf/page`: recebe o arquivo no campo `pdf_file` e retorna o contexto e as recomendações em JSON.
- `GET /citadelas/recomendacoes`: página de recomendações.

Exemplo de envio:

```powershell
curl.exe -F "pdf_file=@artigo.pdf" http://localhost:5000/pdf/page
```

## Configurações opcionais

O arquivo `.env.example` lista todas as variáveis de configuração. Além das chaves do Gemini e do Demografix, é possível configurar:

- `OPENALEX_API_KEY` para as consultas à OpenAlex.
- `SQLALCHEMY_DATABASE_URI` para escolher o banco de dados.
- `CACHE_TYPE` e `CACHE_REDIS_URL` para configurar o cache.
- Credenciais do Google OAuth, email e Cloudinary para os recursos correspondentes.

## Limitações

- PDFs digitalizados como imagem podem não conter texto extraível. O projeto não executa OCR.
- As estimativas do Demografix não devem ser interpretadas como confirmação de gênero.
- A disponibilidade e a qualidade das recomendações dependem dos dados indexados e dos serviços externos.
- As recomendações servem como apoio à pesquisa e devem ser verificadas antes de incluir uma referência no manuscrito.
