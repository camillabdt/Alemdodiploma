# Diagramas da Alumni View

Os diagramas abaixo descrevem a arquitetura, os dados e o funcionamento da Alumni View. Eles estão escritos em [Mermaid](https://mermaid.js.org/), que o GitHub desenha diretamente nesta página.

1. [Arquitetura e implantação](#1-arquitetura-e-implantação)
2. [Fluxo de dados](#2-fluxo-de-dados)
3. [Mapa do site](#3-mapa-do-site)
4. [Sequência do cálculo no Laboratório XAI](#4-sequência-do-cálculo-no-laboratório-xai)
5. [Pipeline do Laboratório XAI](#5-pipeline-do-laboratório-xai)
6. [Casos de uso](#6-casos-de-uso)
7. [Modelo de dados](#7-modelo-de-dados)

## 1. Arquitetura e implantação

A interface em React é compilada e servida pelo mesmo serviço FastAPI, empacotado em um único contêiner Docker no Render. Todos os cálculos ocorrem no servidor. A base do estudo fica numa configuração privada e não faz parte do repositório nem do pacote da interface.

```mermaid
flowchart LR
    U["Gestor de curso<br/>(navegador)"]

    subgraph R["Render · contêiner Docker"]
        direction LR
        F["Interface<br/>React + Vite<br/>(frontend/dist)"]
        subgraph A["Servidor FastAPI · api/main.py"]
            direction TB
            S["Sessões com token<br/>validade de 4 h"]
            D["app/core/data.py<br/>leitura e validação"]
            P["app/core/privacy.py<br/>bloqueio &lt; 10 · supressão &lt; 5"]
            ST["app/core/stats.py<br/>Fisher · Phi · Mann-Whitney · Holm"]
            X["app/core/xai.py<br/>modelos e Shapley"]
            RL["app/core/relatorio.py<br/>PDF · HTML · MD · CSV · JSON"]
        end
    end

    C[("Configuração privada<br/>ALUMNI_STUDY_CSV_BASE64")]
    G["GitHub<br/>código, testes e amostra fictícia"]

    U -- HTTPS --> F
    F -- "/api/*" --> S
    S --> D
    D --> P
    D --> ST
    D --> X
    P --> RL
    C -. "base do estudo<br/>(nunca no repositório)" .-> D
    G -. "build da imagem" .-> R
```

## 2. Fluxo de dados

Da planilha de coleta até o que o gestor vê. Identificadores diretos são removidos antes de a base chegar à plataforma, e a tela recebe apenas resultados agregados.

```mermaid
flowchart LR
    A["Planilha de coleta<br/>registros + perfis públicos"] --> B["Preparação<br/>pipeline/preparar_dados.py<br/>scripts/preparar_csv_coleta.py"]
    B -->|"remove nome, URL do perfil,<br/>cargo e local exatos"| C["CSV no protocolo<br/>15 colunas"]
    C --> D{"Validação na entrada<br/>colunas, tipos, IDs únicos,<br/>indicadores 0 ou 1,<br/>ano × tempo desde a conclusão"}
    D -->|inválido| E["Erro explicado<br/>nada é analisado"]
    D -->|válido| F["Sessão no servidor"]
    F --> G["Painéis descritivos<br/>com filtros"]
    F --> H["Laboratório XAI"]
    G --> I{"Proteção<br/>recorte &lt; 10 bloqueado<br/>grupo &lt; 5 suprimido"}
    H --> I
    I --> J["Interface<br/>apenas agregados"]
    I --> K["Exportações<br/>PDF · HTML · MD · CSV · JSON"]
```

## 3. Mapa do site

A navegação segue o princípio “visão geral primeiro, depois filtros e detalhes sob demanda” (Shneiderman, 1996).

```mermaid
flowchart TB
    H["Alumni View"] --> EA["Espaço de análise"]
    H --> OR["Organização"]
    H --> TR["Em todas as páginas de análise"]

    EA --> VG["Visão geral<br/>totais, cursos, períodos, marcos"]
    EA --> LX["Laboratório XAI<br/>modelos, métricas e contribuições"]
    EA --> IP["Inserção profissional<br/>categorias de cargo e instituições"]
    EA --> TJ["Trajetórias<br/>liderança, progressão,<br/>empreendedorismo, mudança de área"]
    EA --> OG["Origem geográfica<br/>UF de nascimento"]
    EA --> RE["Relações e evidências<br/>associações e testes"]

    OR --> BD["Base de dados<br/>fonte e cobertura"]
    OR --> MT["Metodologia<br/>definições e limites"]

    TR --> FI["Filtros<br/>curso, período, gênero,<br/>faixa etária, cargo, instituição"]
    TR --> EX["Exportar<br/>PDF, HTML, MD, CSV, JSON"]
    LX --> EXX["Exportar análise XAI<br/>JSON com parâmetros e hash"]
```

## 4. Sequência do cálculo no Laboratório XAI

O que acontece quando o gestor escolhe um indicador e clica em **Calcular**. O resultado fica guardado na sessão, então um segundo pedido para o mesmo indicador não recalcula nada.

```mermaid
sequenceDiagram
    autonumber
    actor G as Gestor de curso
    participant I as Interface (React)
    participant S as Servidor (FastAPI)
    participant X as app/core/xai.py

    G->>I: Escolhe o indicador e clica em Calcular
    I->>S: POST /api/explanations/{indicador} (token da sessão)
    S->>S: Valida o indicador e trava a sessão (uma análise por vez)
    alt resultado já calculado nesta sessão
        S-->>I: Resultado guardado
    else primeiro cálculo
        S->>X: explicar_validado(base, indicador)
        X->>X: Confere a base (30 a 1.000 registros, ≥ 10 por classe)
        loop 15 avaliações (5 partições × 3 repetições, semente 2026)
            X->>X: Ajusta codificação e padronização só no treino
            X->>X: Treina regressão logística, Random Forest e referência
            X->>X: Mede AUC ROC, AP e Brier na partição de teste
        end
        X->>X: Shapley exato fora da amostra (16 combinações, 24 registros de fundo)
        X->>X: Confere a soma das contribuições (tolerância 1e-7)
        X-->>S: Métricas, importância global e contribuições por grupo
        S->>S: Guarda na sessão
        S-->>I: JSON só com agregados
    end
    I-->>G: Tabela de métricas e gráficos de contribuição
    opt Exportar
        G->>I: Exportar análise XAI
        I->>S: GET /api/explanations/{indicador}/export
        S-->>G: alumni-view-xai.json (parâmetros, versões e hash SHA-256)
    end
```

## 5. Pipeline do Laboratório XAI

Os passos de `explicar_validado`, na ordem. Tudo o que é aprendido com os dados é ajustado apenas no treino de cada partição, para evitar vazamento.

```mermaid
flowchart TB
    A["Base da sessão<br/>4 fatores: curso, tempo desde a conclusão,<br/>UF de nascimento, tipo de instituição"] --> B{"Critérios mínimos<br/>30 a 1.000 registros<br/>≥ 10 positivos e ≥ 10 negativos"}
    B -->|não atende| Z["Mensagem ao gestor"]
    B -->|atende| C["RepeatedStratifiedKFold<br/>5 partições × 3 repetições · semente 2026"]
    C --> D["No treino de cada partição:<br/>codificação · categorias com &lt; 5 agrupadas · padronização"]
    D --> E1["Regressão logística"]
    D --> E2["Random Forest<br/>150 árvores · profundidade 4 · folha ≥ 10"]
    D --> E3["Referência<br/>prevalência do treino"]
    E1 --> F["Métricas no teste<br/>AUC ROC · AP · Brier<br/>média e DP das 15 avaliações"]
    E2 --> F
    E3 --> F
    E1 --> G["Shapley fora da amostra<br/>1ª repetição · 16 combinações<br/>24 registros de fundo"]
    E2 --> G
    G --> H{"Soma das contribuições<br/>= estimativa?<br/>(tolerância 1e-7)"}
    H -->|sim| I["Importância global (magnitude)<br/>Contribuição por grupo (direção)"]
    F --> J["Resultado agregado<br/>+ parâmetros, versões e hash da base"]
    I --> J
```

## 6. Casos de uso

O ator principal é o gestor de curso (coordenação, NDE ou colegiado). A pesquisadora mantém a instância e a base.

```mermaid
flowchart LR
    G(["👤 Gestor de curso"])
    P(["👤 Pesquisadora / mantenedora"])

    subgraph AV["Alumni View"]
        UC1(("Consultar a<br/>visão geral"))
        UC2(("Filtrar recortes"))
        UC3(("Explorar páginas<br/>temáticas"))
        UC4(("Consultar definições<br/>na Metodologia"))
        UC5(("Calcular e comparar<br/>modelos"))
        UC6(("Ler contribuições<br/>dos fatores"))
        UC7(("Exportar relatório<br/>do recorte"))
        UC8(("Exportar análise XAI"))
        UC9(("Configurar a base<br/>da instância"))
        UC10(("Preparar o CSV<br/>no protocolo"))
    end

    G --- UC1
    G --- UC2
    G --- UC3
    G --- UC4
    G --- UC5
    G --- UC6
    G --- UC7
    G --- UC8
    P --- UC9
    P --- UC10
    UC5 -. inclui .-> UC6
```

## 7. Modelo de dados

O protocolo de importação tem um registro por egresso. Valores desconhecidos são registrados como “Sem Informação”, e não como zero. Colunas como nome, URL do perfil, cargo e local exatos são proibidas e recusadas na leitura.

```mermaid
erDiagram
    EGRESSO {
        string ID_Egresso PK "anonimizado, nunca exibido"
        string Curso_de_Graduacao "filtro e fator"
        int Ano_de_Conclusao
        string Periodo_Conclusao "derivado do ano"
        int Tempo_desde_Conclusao "relativo ao ano de referência; fator"
        string Genero "filtro; não é fator"
        string Faixa_Etaria "filtro"
        string UF_Nascimento "origem geográfica; fator"
        string Regiao_Nascimento
        string Categoria_Cargo "inserção; não é fator"
        string Tipo_Instituicao "inserção; fator"
        int Indicador_Lideranca "0 ou 1"
        int Indicador_Progressao "0 ou 1"
        int Indicador_Empreendedorismo "0 ou 1"
        int Indicador_Mudanca_Area "0 ou 1; não modelado"
    }
```
