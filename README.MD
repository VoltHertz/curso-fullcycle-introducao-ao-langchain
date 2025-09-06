# Curso LangChain - Aluno

## Visão Geral
Repositório de estudos e projetos práticos do curso de LangChain. Aqui serão desenvolvidos exemplos de uso de LLMs em Python utilizando LangChain para construir chains, agents, memória conversacional, RAG (Retrieval Augmented Generation) e integrações com ferramentas externas.

## Objetivos do Repositório
- Consolidar conceitos vistos no curso
- Criar um acervo evolutivo de exemplos
- Servir como base para futuros projetos de IA generativa
- Facilitar repetição e experimentação rápida

## Tecnologias Principais
- Python 3.13
- LangChain
- OpenAI / Outras APIs de LLM (quando configuradas)
- Vector Stores (FAISS / Chroma / outros)
- Jupyter Notebooks (exploração)

## Pré-requisitos
- Python 3.13+ instalado (já verificado)
- Git
- (Opcional) Chaves de API para provedores LLM (ex: OPENAI_API_KEY)

## Configuração Rápida
```bash
git clone https://github.com/seu-usuario/Curso-Langchain-Aluno.git
cd Curso-Langchain-Aluno
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install --upgrade pip
# (quando existir)
pip install -r requirements.txt
```

## Variáveis de Ambiente (Exemplo)
Crie um arquivo `.env` (não commitar se contiver segredos):
```
OPENAI_API_KEY=coloque_sua_chave_aqui
LANGCHAIN_TRACING_V2=true
LANGCHAIN_API_KEY=opcional
```
Para carregar automaticamente, poderá ser usado `python-dotenv` (adicionar depois em requirements).

## Estrutura Sugerida
```
Curso-Langchain-Aluno/
├── src/                  # Scripts e módulos Python
│   ├── chains/           # Exemplos de chains
│   ├── agents/           # Exemplos de agents
│   ├── rag/              # Pipelines de RAG
│   └── utils/            # Funções de apoio
├── notebooks/            # Notebooks exploratórios
├── data/                 # Dados locais (não sensíveis)
├── docs/                 # Anotações adicionais
├── tests/                # (Futuro) Testes automatizados
├── requirements.txt      # Dependências
├── .env.example          # Modelo de variáveis de ambiente
├── .gitignore            # Arquivos ignorados
└── README.md             # Este arquivo
```

## Uso Básico
Exemplo de execução de um script:
```bash
python src/chains/exemplo_chain_basico.py
```
Executar um notebook:
```bash
jupyter notebook
```

## Boas Práticas Internas
- Nome de branch: `feature/descricao-curta` ou `fix/descricao-curta`
- Commits claros (imperativo): `Adiciona chain de sumarização`
- Manter scripts idempotentes (podem rodar várias vezes)
- Isolar chaves em `.env`

## Próximos Passos (Backlog Inicial)
- [ ] Adicionar `requirements.txt`
- [ ] Criar primeira chain simples (prompt + LLM)
- [ ] Adicionar exemplo de memória conversacional
- [ ] Implementar pipeline RAG simples (FAISS + OpenAI)
- [ ] Adicionar notebook de exploração de embeddings

## Contribuição
1. Fork
2. Crie uma branch: `git checkout -b feature/minha-feature`
3. Commit: `git commit -m 'Implementa X'`
4. Push: `git push origin feature/minha-feature`
5. Abra Pull Request

## Licença
MIT — veja `LICENSE` (adicionar caso ainda não exista).

## Contato
Abra uma issue para dúvidas ou sugestões.

---
> Atualize este README conforme o repositório evoluir.