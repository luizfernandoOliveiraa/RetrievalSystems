# Assistente do Jornada de Dados (RAG com Self-Query)
Pipeline RAG completa: Ingestão, Consulta e Observabilidade

Este projeto demonstra como construir um **pipeline completo de Recuperação e Geração (RAG)** usando:
- **LangChain** → integração entre LLMs e bancos vetoriais.  
- **LangGraph** → orquestração de nós e controle de fluxo.  
- **Langfuse** → observabilidade e logging de cada execução.  
- **Qdrant** → vetor store local (armazenamento vetorial).  
- **Google Gemini** → LLM (`gemini-2.5-flash`) e modelo de Embeddings (`gemini-embedding-2-preview`).
- **Streamlit** → interface interativa para o usuário final.

O objetivo é mostrar, de forma prática, como montar uma aplicação jurídica capaz de responder perguntas sobre **súmulas do Tribunal de Contas de Minas Gerais (TCEMG)** com base em documentos PDF indexados.

---

## ⚙️ Estrutura do Projeto
```
ragpipeline/
├── app/
│   ├── graph/
│   │   ├── rag_graph.py      # Grafo principal do LangGraph para streaming
│   │   └── prompt.py         # Prompts e templates do sistema jurídico
│   ├── ingest/
│   │   ├── embed_qdrant.py   # Configuração de Embeddings (Gemini) e conexão Qdrant
│   │   └── extract_text.py   # Extração de texto (MarkItDown) e metadados via LLM
│   ├── retrieval/
│   │   └── retriever.py      # SelfQueryRetriever configurado para Qdrant
│   └── utils/
│       └── settings.py       # Configurações globais e variáveis de ambiente
│
├── pyproject.toml            # Dependências gerenciadas pelo padrão moderno do Python
├── uv.lock                   # Lockfile do uv para dependências reprodutíveis
├── app.py                    # Interface Streamlit
└── README.md
```

---

## 🧩 Arquitetura Geral
O fluxo principal consiste na ingestão dos PDFs, que são processados e armazenados no Qdrant com chunks divididos e classificados por metadados inteligentes (usando Gemini). Na etapa de consulta, o `SelfQueryRetriever` traduz perguntas em linguagem natural para filtros estruturados, recupera do vetor store e então a ferramenta LLM responde em streaming.

---

## 🧠 Conceitos-Chave
- **RAG (Retrieval-Augmented Generation)**  
  Combina busca semântica com geração de texto. O modelo recupera contexto real antes de gerar a resposta.  

- **Self-Query Retriever**  
  Permite que o próprio modelo **entenda a pergunta** e monte filtros estruturados automaticamente (por exemplo, filtrar por `status_atual` ou `data_status_ano`).  

- **LangGraph**  
  Controla o fluxo entre os nós (`retrieve → generate → END`) e o estado global. Permite também gerenciar fluxos de streaming complexos.

- **Langfuse**  
  Garante **observabilidade completa**: rastreamento de spans, tokens e tempo de execução.

---

## 🚀 Como Executar o Projeto Localmente

### 1️⃣ Pré-requisitos
- [Docker Desktop](https://www.docker.com/products/docker-desktop)  
- [uv](https://docs.astral.sh/uv/) instalado (gerenciador de dependências PyPI ultra-rápido)
- Python 3.11+  
- Contas para as chaves de API:
  - Google Gemini (Google AI Studio)
  - [Langfuse Cloud](https://us.cloud.langfuse.com/)
- Clonar o repositório e entrar na pasta do projeto:

```bash
git clone https://github.com/seu-usuario/rag-project.git
cd rag-project
```

---

### 2️⃣ Subir o Qdrant localmente
```bash
docker run -d --name qdrant -p 6333:6333 qdrant/qdrant
```

---

### 3️⃣ Configurar variáveis de ambiente
Crie um arquivo `.env` na raiz do projeto contendo as credenciais:

```env
GOOGLE_API_KEY=AIzaSy...
LANGFUSE_PUBLIC_KEY=pk-xxxxxxxxxxxxxxxxxx
LANGFUSE_SECRET_KEY=sk-xxxxxxxxxxxxxxxxxx
LANGFUSE_HOST=https://us.cloud.langfuse.com
QDRANT_HOST=localhost
QDRANT_PORT=6333
```

---

### 4️⃣ Instalar dependências
O projeto utiliza o **uv** e contém um `pyproject.toml`.
Para inicializar o ambiente e sincronizar as dependências:
```bash
uv sync
```

---

### 5️⃣ Ingerir os documentos
Coloque seus arquivos PDF na pasta `sumulas/`.  
Você pode baixar documentos oficiais do TCE-MG aqui:  
🔗 [https://www.tce.mg.gov.br/Noticia/Detalhe/67](https://www.tce.mg.gov.br/Noticia/Detalhe/67)

Depois execute a rotina de extração e ingestão (o processo usará o Gemini e o MarkItDown para estruturar os dados):

```bash
uv run python -m app.ingest.extract_text
```

Isso criará a coleção `sumulas_jornada` no Qdrant, inserindo os textos extraídos e os metadados.

---

### 6️⃣ Executar o app
Suba o sistema com a interface do Streamlit:
```bash
uv run streamlit run app.py
```

Abra o navegador em **http://localhost:8501**, faça perguntas em linguagem natural e observe a consulta auto-gerada antes de consumir a resposta construída via Retrieval!

---

## 🧮 Como o Projeto Lida com Datas
> 🗓️ O Qdrant só suporta comparações (`<`, `>`) em valores numéricos, não em strings.

Como os metadados frequentemente vêm no formato `DD/MM/AA`, comparações lexicográficas dão errado:
```
'01/01/10' > '31/12/09'  # (errado, pois compara texto)
```

**Solução:**  
Durante a ingestão usando o Gemini, o campo `data_status` também extrai o **ano (inteiro)** para `data_status_ano`, ex.:

```
"07/04/14" → 2014
```

Isso permite aplicar filtros numéricos corretos no `SelfQueryRetriever`, facilitando buscas temporais com `lt`/`gt`.

## 💡 Dica sobre Datas e Comparações
> O tradutor de queries do Qdrant do LangChain geralmente só permite **filtros de igualdade (==)** para textuais sem parse.  
> Por isso o extrator de metadados em `extract_text.py` já consolida as informações principais (`status_atual` e `data_status_ano`), para que o provedor não falhe na construção de lógicas contextuais.

---

## 📊 Observabilidade com Langfuse
Cada execução é nativamente rastreada no painel da Langfuse usando o Callback de integração (`CallbackHandler()`), incluindo:

- Prompt e contexto formatado em LangGraph
- Tokens consumidos nas etapas e chunks via Qdrant
- Velocidade de streaming

🔗 [Acesse o painel Langfuse Cloud](https://us.cloud.langfuse.com/)  
para visualizar seus **traces em tempo real**.

---

## 🔗 Referências Técnicas
- 📄 [MarkItDown (Microsoft)](https://github.com/microsoft/markitdown) – extração de texto e metadados dos PDFs.  
- 🤖 [LangChain Google GenAI](https://python.langchain.com/docs/integrations/platforms/google) – integração nativa para LLM Gemini.
- 💾 [Qdrant LangChain API](https://python.langchain.com/api_reference/qdrant/qdrant/langchain_qdrant.qdrant.QdrantVectorStore.html) – integração vetorial.  
- 🔍 [SelfQueryRetriever Docs](https://python.langchain.com/api_reference/langchain/retrievers/langchain.retrievers.self_query.base.SelfQueryRetriever.html)  
- 🕷️ [LangGraph](https://langchain-ai.github.io/langgraph/) - Estruturação de grafos e RAG em fluxo.
