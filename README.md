# 🗄️ Laboratório AWS — Consultas SQL com Cláusulas WHERE e Operadores

![Badge AWS](https://img.shields.io/badge/AWS-RDS_MySQL-orange) ![Badge SQL](https://img.shields.io/badge/SQL-SELECT_WHERE_Clause-blue) ![Badge Operators](https://img.shields.io/badge/Operators-BETWEEN_LIKE_Functions-critical) ![Badge Status](https://img.shields.io/badge/Status-Concluído-brightgreen)

Este repositório documenta um laboratório prático realizado com operações de consulta SQL em banco de dados MySQL na AWS, explorando cláusulas WHERE, operadores e funções para filtragem de dados.

---

## 🎯 Objetivos do Laboratório

Após a execução do laboratório, o aluno será capaz de:

- Escrever condições de busca usando a cláusula **WHERE**
- Utilizar o operador **BETWEEN** para consultas por intervalo
- Aplicar o operador **LIKE** com caracteres curinga
- Criar aliases de coluna com o operador **AS**
- Utilizar funções em instruções **SELECT**
- Implementar funções em cláusulas **WHERE**

---

## 📋 Cenário do Laboratório

Ambiente de banco de dados `world` com três tabelas relacionais:

| Tabela | Descrição | Registros |
|--------|-----------|-----------|
| `country` | Países do mundo | 239 países |
| `city` | Cidades | Tabela relacionada |
| `countrylanguage` | Idiomas por país | Tabela relacionada |

**Fonte dos dados**: Statistics Finland - Dados regionais gerais

---

## 🛠️ Execução do Laboratório

### 1) Conexão e Ambiente Inicial
![Conexão MySQL](images/foto1.jpeg)

**Estado inicial do banco:**
```sql
SHOW DATABASES;
-- information_schema, mysql, performance_schema, world

SELECT * FROM world.country;
-- 239 rows in set (0.001 sec)
```

---

### 2) Consulta com WHERE e Operador AND
![Consulta com WHERE](images/foto1.jpeg)

**Países com população entre 50-100 milhões:**
```sql
SELECT Name, Capital, Region, SurfaceArea, Population 
FROM world.country 
WHERE Population >= 50000000 AND Population <= 100000000;
```

**Resultado:**
- 14 países retornados
- População entre 51.654.000 e 98.881.000
- Regiões variadas incluindo África, Europa e Ásia

---

### 3) Consulta com Operador BETWEEN
**Mesmo resultado usando BETWEEN:**
```sql
SELECT Name, Capital, Region, SurfaceArea, Population 
FROM world.country 
WHERE Population BETWEEN 50000000 AND 100000000;
```

**Vantagem:** Consulta mais legível e intuitiva

---

### 4) Consulta com Operador LIKE e Função SUM
![Consulta com LIKE e SUM](images/foto1.jpeg)

**População total da Europa:**
```sql
SELECT sum(Population) from world.country WHERE Region LIKE "%Europe%";
```

**Resultado:**
```
| sum(Population) |
|-----------------|
|      634947800  |
```

---

### 5) Consulta com Alias de Coluna (AS)
**Melhorando a legibilidade:**
```sql
SELECT sum(Population) as "Europe Population Total" 
from world.country 
WHERE region LIKE "%Europe%";
```

**Resultado:**
```
| Europe Population Total |
|-------------------------|
|           634947800     |
```

---

### 6) Consulta Case-Insensitive com LOWER()
![Consulta Case-Insensitive](images/foto2.jpeg)

**Busca por regiões contendo "central":**
```sql
SELECT Name, Capital, Region, SurfaceArea, Population 
from world.country 
WHERE LOWER(Region) LIKE "%central%";
```

**Resultado:**
- 31 países retornados
- Regiões: "Central Africa", "Central America", "Southern and Central Asia"
- Solução para problemas de case sensitivity

---

## 🎓 Desafio Resolvido

**Consulta: Soma da área superficial e população da América do Norte**
```sql
SELECT SUM(SurfaceArea) as "N. America Surface Area", 
       SUM(Population) as "N. America Population" 
FROM world.country 
WHERE Region = "North America";
```

---

## 📊 Operadores e Funções Utilizados

### Operadores de Comparação
- `>=` (Maior ou igual)
- `<=` (Menor ou igual)
- `BETWEEN` (Intervalo inclusivo)

### Operadores Lógicos
- `AND` (Conjunção lógica)

### Operadores de Padrão
- `LIKE` com `%` (Qualquer sequência de caracteres)

### Funções de Agregação
- `SUM()` (Soma de valores)
- `LOWER()` (Conversão para minúsculas)

### Cláusulas SQL
- `WHERE` (Filtragem de registros)
- `AS` (Alias de coluna)

---

## 🎯 Conclusões do Laboratório

### ✅ Competências Demonstradas
- **Filtragem Avançada**: Uso eficiente de cláusulas WHERE com múltiplas condições
- **Consultas por Intervalo**: BETWEEN para ranges numéricos e temporais
- **Busca por Padrões**: LIKE com wildcards para texto parcial
- **Agregação de Dados**: Funções SUM com filtros específicos
- **Case Management**: LOWER() para buscas case-insensitive
- **Melhoria de Legibilidade**: Aliases com AS para resultados claros

### 🔧 Melhores Práticas Aprendidas
- **BETWEEN vs AND**: BETWEEN oferece melhor legibilidade para intervalos
- **Case Sensitivity**: Usar LOWER()/UPPER() para garantir compatibilidade
- **Wildcards**: % para padrões flexíveis em buscas textuais
- **Aliases**: Melhoram a compreensão dos resultados
- **Performance**: Filtros WHERE reduzem transferência de dados

### 🚀 Aplicações Práticas
- Relatórios empresariais com filtros dinâmicos
- Buscas em sistemas de catálogo
- Análises demográficas e geográficas
- Sistemas de recomendação com filtros múltiplos
- Dashboards com métricas agregadas

---

**Laboratório concluído com sucesso**  
*AWS re:Start - Programa de Formação em Cloud Computing*  
*"Mastering data filtering with SQL WHERE clauses and operators"*