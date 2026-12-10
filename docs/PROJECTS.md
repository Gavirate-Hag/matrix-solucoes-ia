# Estudos de caso técnicos | Project case studies

[Voltar ao portfólio](../README.md) · [English overview](../README.en.md)

Os dois projetos públicos abaixo foram selecionados a partir de seus READMEs. A documentação não representa execução de testes, revisão integral do código ou validação por clientes.

## 01 — MatrixOS: plataforma de adoção de IA

**Repositório:** [Plataforma-matrixos](https://github.com/Gavirate-Hag/Plataforma-matrixos) · [README de origem](https://github.com/Gavirate-Hag/Plataforma-matrixos/blob/main/README.md)

**Problema:** pequenas e médias empresas precisam identificar oportunidades de IA, comparar prioridades e organizar a capacitação e a implementação.

**Solução documentada:** protótipo com catálogo de 200 soluções em oito áreas, 80 formações em oito escolas, ferramentas de diagnóstico, ROI, priorização e construção de agentes, além de uma área de membros.

**Arquitetura documentada:**

```mermaid
flowchart TD
  A[Catálogos em texto] --> B[Script de geração Python]
  B --> C[data/catalogo.js]
  C --> D[Interface web no navegador]
  D --> E[localStorage]
```

**Execução local:** clonar o repositório e executar `python3 -m http.server 8000`, acessando `http://localhost:8000`.

**Limites:** sem autenticação real, backend de produção ou pagamento; aulas sem vídeos gravados; consultor roteirizado; exemplos de cases e preços não constituem resultados reais.

**Próxima validação:** testar fluxos com usuários, acessibilidade, consistência dos dados e cálculo de ROI. Medir tempo para concluir um diagnóstico, taxa de conclusão e qualidade da priorização. Não há métricas verificadas disponíveis neste portfólio.

## 02 — Matrix Platform: jornada comercial de soluções de IA

**Repositório:** [Plat-matrix](https://github.com/Gavirate-Hag/Plat-matrix) · [README de origem](https://github.com/Gavirate-Hag/Plat-matrix/blob/main/README.md)

**Problema:** organizar aprendizado, prospecção, diagnóstico, elaboração de propostas e entrega de projetos de IA.

**Solução documentada:** catálogo de 20 soluções, CRM, biblioteca de prompts, propostas, calculadora de preços, métricas e gestão de projetos.

**Arquitetura documentada:**

```mermaid
flowchart LR
  A[Interface web estática] --> B[CRM e propostas]
  A --> C[Catálogo e diagnóstico]
  B --> D[localStorage]
  C --> D
  D --> E[Backup e restauração]
```

**Execução local:** clonar o repositório e executar `python3 -m http.server 8000`.

**Limites:** ausência de backend, persistência restrita ao navegador; o consultor IA depende do ambiente Claude conforme o README. A documentação informa um workflow de publicação no GitHub Pages, mas a disponibilidade do site não foi testada.

**Próxima validação:** testar exportação e restauração de dados, fluxos do CRM e consistência de propostas. Medir tempo de preparação de proposta e taxa de conclusão dos fluxos.

## Evolução proposta (não implementada)

- Consolidar requisitos e evitar duplicação entre as duas plataformas.
- Implementar API, persistência, autenticação e autorização por organização.
- Integrar modelos de linguagem com avaliação, limites de custo e trilhas de auditoria.
- Automatizar testes e deploy com ambientes separados.
- Publicar demonstração com dados sintéticos e registrar resultados de pilotos autorizados.

## Evidence policy

Project descriptions are based on linked documentation. Catalog size is not customer impact. No revenue, accuracy, adoption or ROI claims are made without evidence.
