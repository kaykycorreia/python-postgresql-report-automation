# python-postgresql-report-automation
Este projeto consiste em uma automação desenvolvida em Python para extração de dados de um banco PostgreSQL, geração de relatórios em Excel e organização automática dos arquivos em diretórios estruturados, com registro de logs para monitoramento da execução

A solução foi criada para substituir processos manuais de geração de relatórios, garantindo padronização, agilidade e confiabilidade dos dados.

---

## ⚙️ Funcionalidades
- Conexão automática com banco de dados PostgreSQL
- Execução de queries com datas dinâmicas
- Geração de relatórios em Excel
- Organização dos arquivos por data de execução
- Atualização automática da pasta "Relatórios de Hoje"
- Geração de logs detalhados por execução
- Tratamento e padronização de colunas de data

---

## 🧠 Como a Automação Funciona
1. Cria e valida a estrutura de pastas necessárias
2. Conecta ao banco de dados PostgreSQL
3. Executa consultas SQL para diferentes relatórios
4. Processa e normaliza os dados retornados
5. Exporta os relatórios em Excel
6. Organiza os arquivos em pastas por data
7. Registra todas as etapas em arquivos de log

---

## 📊 Resultados e Benefícios
- Redução significativa do tempo gasto com geração manual de relatórios
- Padronização dos arquivos entregues
- Facilidade de auditoria por meio de logs
- Processo confiável e reutilizável
- Base preparada para integração com ferramentas de automação (ex: Power Automate)

---

## 🛠️ Tecnologias Utilizadas
- Python
- PostgreSQL
- Psycopg2
- Pandas
- SQL
- Excel (XLSX)

---

## ▶️ Como Executar
1. Configure as variáveis de ambiente do banco de dados
2. Instale as dependências:
```bash
pip install psycopg2 pandas

python report_automation.py
