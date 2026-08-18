```markdown
# 📘 Manual Técnico: Execução e Carga de Dados (ETL)

Este guia descreve os passos necessários para iniciar a infraestrutura do sistema **Caminhos da Imunização** e realizar a carga da base de dados oficial utilizando o script de ETL.

---

## 1. Como Executar o Sistema (Infraestrutura)

O sistema foi desenhado para rodar de forma isolada utilizando contêineres, garantindo que o Banco de Dados, Backend e Frontend subam juntos sem conflitos.

### Passo a passo:
1. **Clone o repositório** e acesse a pasta raiz do projeto.
2. **Configure as Variáveis de Ambiente:** Crie um arquivo `.env` na raiz do projeto com as credenciais do banco. Exemplo:
   ```env
# Configurações do Banco de Dados

DB_USER=admin
DB_PASSWORD=senha_super_segura
DB_NAME=vacinacao_ce_db

DATABASE_URL=postgresql+psycopg2://admin:senha_super_segura@localhost:5433/vacinacao_ce_db

# Configurações de Segurança do Backend

JWT_SECRET_KEY=sua_chave_secreta_jwt_aqui_para_criptografia


DEFAULT_ADMIN_EMAIL=admin@imunizacao.local
DEFAULT_ADMIN_PASSWORD=Admin@123

```

3. **Suba os Contêineres:** No terminal, execute o comando abaixo para construir as imagens e iniciar os serviços:
```bash
docker compose up -d --build

```


4. **Acesso aos Serviços:**
* **Frontend (Dashboard):** `http://localhost:8501`
* **Backend (Documentação da API):** `http://localhost:8000/docs`



---

## 2. Processo de Carga de Dados e Pós-Carga (ETL)

Como a base de vacinação original possui milhões de registros e um arquivo muito pesado, ela não é lida em tempo real pela aplicação. Você precisará rodar o script de ETL localmente para processar o arquivo CSV e popular o banco de dados PostgreSQL.

### Passo a passo para a Carga (ETL):

**Passo 2.1: Preparar o arquivo de dados**

* Você receberá a base de dados original compactada em formato `.zip`.
* **Descompacte o arquivo `.zip**` e coloque o arquivo `.csv` resultante no diretório esperado pelo script (geralmente dentro da pasta `etl/` ou na raiz, conforme configurado no seu código).

**Passo 2.2: Instalar as dependências do ETL**
O script de processamento em Python exige algumas bibliotecas específicas de dados e conexão com o banco. No seu terminal (certifique-se de ter o Python instalado), execute:

```bash
pip install pandas sqlalchemy python-dotenv psycopg2-binary

```

**Passo 2.3: Executar a Pós-Carga**
Com o banco de dados rodando (via Docker) e o arquivo descompactado no local correto, dispare o script que fará a leitura em lotes (chunks), aplicará as regras de negócio e inserirá os dados no PostgreSQL:

```bash
python etl/etl_vacinacao.py

```

> **⚠️ Nota de Desempenho:** O tempo de execução deste script dependerá da capacidade de processamento da sua máquina, pois ele está lidando com a consolidação e compressão de milhões de linhas da base do estado. Aguarde a finalização com a mensagem de sucesso no terminal.

Após a finalização do script, seu banco estará completamente populado e o Dashboard no Streamlit já refletirá os dados carregados!

```

```
