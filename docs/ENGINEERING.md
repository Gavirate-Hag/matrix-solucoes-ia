# Padrão de engenharia e entrega | Engineering playbook

[Portfólio](../README.md) · [Estudos de caso](PROJECTS.md)

Este documento define práticas propostas para futuros projetos. Não afirma que os controles já estejam implantados.

## Ciclo Forward Deployed Engineering

| Etapa | Entrega verificável |
|---|---|
| Discovery | Problema, stakeholders, restrições e baseline |
| Design | Arquitetura, requisitos, riscos e critérios de aceitação |
| Prototype | Demonstração com dados representativos ou sintéticos |
| Evaluation | Testes funcionais, qualidade do modelo e custos |
| Deployment | Ambiente controlado, observabilidade e rollback |
| Handover | Documentação, treinamento, suporte e revisão de resultados |

## Critérios de maturidade

| Estágio | Critérios mínimos |
|---|---|
| Pesquisa | Hipótese, referência, licença e experimento reproduzível |
| Protótipo | Fluxo demonstrável, limitações documentadas |
| MVP | Usuário-alvo, funcionalidades mínimas, testes e dados protegidos |
| Piloto | Ambiente delimitado, baseline, métricas, autorização e suporte |
| Produção | Segurança, testes, monitoramento, backup, rollback e operação |

## Checklist de entrega

- [ ] README bilíngue, instruções reproduzíveis e screenshots atualizados.
- [ ] Licenças e atribuição de código de terceiros verificadas.
- [ ] Requisitos, arquitetura e decisões técnicas registrados.
- [ ] Testes funcionais e de integração, incluindo casos de falha.
- [ ] Segredos fora do Git; permissões mínimas e revisão de dependências.
- [ ] Dados de demonstração sintéticos ou devidamente autorizados.
- [ ] Logs estruturados, indicadores de desempenho e custos.
- [ ] Aprovação humana para ações sensíveis ou irreversíveis.
- [ ] Plano de implantação, recuperação e rollback.
- [ ] Evidências de impacto comparadas com um baseline.

## IA agêntica e integrações

Separar interfaces, orquestração, políticas, ferramentas, memória e observabilidade. Registrar chamadas de ferramentas, decisões operacionais, falhas e aprovações, sem armazenar segredos ou dados pessoais desnecessários.

## Sistemas industriais

Modelos simulados não substituem validação de processo. Integrações com CLPs e SCADA devem começar em modo somente leitura, respeitar intertravamentos independentes e passar por validação de engenharia antes de qualquer comando de atuação.

## Mensuração

Para cada caso de uso, definir baseline, população ou amostra, janela de avaliação, custo de operação e critérios de sucesso. Distinguir resultados observados de estimativas ou metas.
