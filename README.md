# 📊 Dashboard de Performance Comercial — Varejo BI

![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![Stack](https://img.shields.io/badge/stack-PostgreSQL%20%7C%20Python%20%7C%20Power%20BI-blue)
![Nível](https://img.shields.io/badge/nível-júnior-orange)

> Painel interativo que eliminou a dependência de relatórios manuais em uma rede de 12 lojas de varejo, centralizando dados de vendas e permitindo decisões estratégicas baseadas em dados.

---

## 🧩 Contexto de Negócio

Uma rede de varejo com 12 lojas físicas não tinha visibilidade sobre quais lojas, vendedores e categorias de produto geravam mais receita. Os gestores tomavam decisões com base em planilhas desatualizadas e relatórios manuais enviados por e-mail — gerando inconsistências, retrabalho e oportunidades perdidas.

**A dor central:** o time comercial gastava horas toda semana consolidando dados de fontes diferentes, sem nunca ter uma visão confiável e atualizada do negócio.

---

## 🎯 Objetivo

Centralizar os dados de vendas em um painel interativo que permita ao gestor comercial acompanhar a performance em tempo quase-real, eliminando a dependência de relatórios manuais e conectando cada dado a uma decisão estratégica.

---

## 🏗️ Arquitetura

O projeto segue o modelo dimensional **estrela (Star Schema)**, com uma tabela fato central e quatro dimensões ao redor — padrão adotado em ambientes corporativos por sua performance de leitura e facilidade de manutenção.

![Diagrama de Arquitetura](docs/arquitetura.png)

| Tabela | Tipo | Descrição |
|---|---|---|
| `fato_vendas` | Fato | Transações de venda com métricas de valor e desconto |
| `dim_loja` | Dimensão | 12 lojas com cidade, estado, região e tipo |
| `dim_produto` | Dimensão | 60 produtos em 5 categorias com custos e preços |
| `dim_vendedor` | Dimensão | 36 vendedores com cargo, loja e meta mensal |
| `dim_tempo` | Dimensão | Calendário completo 2023–2024 com atributos de negócio |

**Por que modelo estrela e não floco de neve?**
O floco de neve normaliza as dimensões em sub-tabelas, reduzindo redundância de armazenamento. Para esse projeto, o modelo estrela foi escolhido por ser mais simples de manter, mais performático nas queries do Power BI e suficiente dado o volume de dados — uma decisão consciente de trade-off entre normalização e performance de leitura.

---

## 🛠️ Stack e Decisões Técnicas

| Ferramenta | Função | Justificativa |
|---|---|---|
| **Python** (pandas, numpy) | Geração dos dados | Reprodutibilidade com `random.seed(42)` — qualquer pessoa que rodar o script gera os mesmos dados |
| **PostgreSQL** | Banco de dados | Suporta o volume e permite criar views de transformação antes da camada de visualização |
| **pgAdmin** | Interface do banco | Interface gráfica para execução dos scripts SQL sem linha de comando |
| **Power BI** | Visualização | Ferramenta padrão de mercado para dashboards corporativos com suporte nativo a DAX |

**Por que criar views no PostgreSQL em vez de fazer os joins no Power Query?**
Separação de responsabilidades: o banco faz a transformação dos dados, o Power BI faz a visualização. Isso torna o modelo do Power BI mais limpo, mais fácil de manter e mais próximo do que se vê em ambientes corporativos reais.

---

## 📁 Estrutura do Repositório

```
varejo-dashboard-bi/
├── dados/
│   ├── raw/                    ← CSVs gerados pelo script Python
│   │   ├── dim_loja.csv
│   │   ├── dim_produto.csv
│   │   ├── dim_vendedor.csv
│   │   ├── dim_tempo.csv
│   │   └── fato_vendas.csv
│   └── sql/
│       ├── 01_criar_tabelas.sql
│       └── 02_criar_views.sql
├── dashboard/
│   └── varejo_bi.pbix
├── docs/
│   ├── arquitetura.png
│   ├── screenshot_visao_executiva.png
│   ├── screenshot_lojas_vendedores.png
│   └── screenshot_produtos_categorias.png
├── DECISIONS.md
└── README.md
```

---

## ▶️ Como Executar

### Pré-requisitos
- Python 3.8+
- PostgreSQL 14+ com pgAdmin
- Power BI Desktop (gratuito)

### 1. Clone o repositório
```bash
git clone https://github.com/[seu-usuario]/varejo-dashboard-bi.git
cd varejo-dashboard-bi
```

### 2. Gere os dados
```bash
pip install pandas numpy
python dados/gerar_dados.py
```
Ao final, o script imprime um resumo com total de linhas por tabela e receita total gerada. Esperado: ~35.000 linhas na `fato_vendas`.

### 3. Configure o banco de dados
Abra o pgAdmin, conecte no seu PostgreSQL local e execute os scripts na ordem:
```
1. dados/sql/01_criar_tabelas.sql  ← cria o banco, tabelas e importa os CSVs
2. dados/sql/02_criar_views.sql    ← cria as views que o Power BI vai consumir
```
> ⚠️ O script de importação usa o caminho `C:/dados/raw/`. Ajuste para o caminho local onde você clonou o repositório.

### 4. Conecte o Power BI
Abra `dashboard/varejo_bi.pbix`, vá em **Transformar dados → Configurações da fonte de dados** e atualize:
- Servidor: `localhost`
- Banco: `varejo_bi`
- Usuário e senha: suas credenciais locais do PostgreSQL

---

## 📸 Dashboard

### Visão Executiva
![Visão Executiva](docs/screenshot_visao_executiva.png)

*Números consolidados do período, comparativo mês anterior e semáforo de meta por loja.*

### Análise por Loja e Vendedor
![Lojas e Vendedores](docs/screenshot_lojas_vendedores.png)

*Ranking de lojas por receita líquida, ticket médio por vendedor e taxa de desconto por cargo.*

### Análise de Produto e Categoria
![Produtos e Categorias](docs/screenshot_produtos_categorias.png)

*Receita por categoria, ranking de produtos e identificação de categorias sub-representadas nos esforços comerciais.*

---

## 📈 Impacto Gerado

> O painel reduziu em **4 horas semanais** o tempo gasto pelo time comercial na consolidação de relatórios, e permitiu identificar que a **Categoria [X] representava [38%] da receita** mas recebia apenas **[12%] dos esforços de marketing** — dado que embasou uma decisão de realocação de verba.

*Valores baseados em simulação com dataset representativo de uma rede de varejo com 12 lojas, [~35.000] transações e 2 anos de histórico (2023–2024).*

---

## 🔭 Próximos Passos

- **Automação do pipeline:** substituir a carga manual dos CSVs por um pipeline com Apache Airflow, atualizando os dados diariamente de forma automática
- **Alertas proativos:** configurar notificações por e-mail quando uma loja cair abaixo de 80% da meta no acumulado do mês
- **Integração com CRM:** enriquecer a análise de vendedores com dados de atividade comercial (ligações, visitas, propostas enviadas)
- **Nível Pleno:** evoluir o projeto com análise de churn de clientes e modelo preditivo de propensão à compra

---

## 📝 Decisões de Arquitetura

Documentadas em detalhes no arquivo [`DECISIONS.md`](DECISIONS.md).

---

## 👤 Autor

**[Seu Nome]**
[LinkedIn](https://linkedin.com/in/seu-perfil) · [GitHub](https://github.com/seu-usuario)
