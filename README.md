# SI-ILPI — Sistema Interno de Gestão e Assistência em ILPI

> Plataforma integrada de gestão clínica, protocolos multiprofissionais e apoio operacional para Instituições de Longa Permanência para Idosos, alinhada à **RDC ANVISA nº 502/2021** e a padrões de acreditação **ONA**.

Este repositório é a **apresentação pública** do projeto. O código de produção fica em repositório privado, por envolver dados de saúde. Todas as capturas e exemplos usam **dados fictícios**.

## O problema
ILPIs lidam ao mesmo tempo com prontuário, plano terapêutico, escala de equipe, sinais vitais, exames, saídas e relatórios de plantão, muitas vezes em papel e planilhas soltas. Informação que não chega a tempo vira risco para o residente e retrabalho para a equipe.

## Funcionalidades
- **PIA** — Plano Individual de Atendimento e avaliações multiprofissionais
- **NEWS 2** — monitoramento de sinais vitais com alertas precoces
- **Censo de enfermagem** e controle de exames
- **Saídas e retornos** de residentes, com acompanhantes
- **Escalas de trabalho** com rodízio de quartos e de almoço, exportação para Excel e PDF
- **Relatórios de plantão** que alimentam o DDSS da equipe
- **Protocolos clínicos com IA (Lumi)**, versionados e auditáveis
- **Servidor MCP** para agentes de IA consultarem o sistema respeitando as permissões do usuário conectado (OAuth + RLS)

## Arquitetura
- **Front-end:** React 19, TanStack Start/Router, TypeScript, Tailwind CSS 4, Radix UI
- **Back-end e dados:** Supabase (PostgreSQL com Row Level Security, Auth e Storage)
- **Build e deploy:** Vite e Nitro
- **Integração com IA:** servidor MCP próprio (`/mcp`) com ferramentas de leitura de residentes, avaliações, censo, relatórios de plantão e NEWS 2

## Segurança e privacidade
- Acesso por perfil, com regras no banco (RLS), não só na tela
- Nenhum dado real de residente neste repositório público
- Segredos fora do código; apenas `.env.example` sem valores

## Roadmap
- [ ] Testes automatizados das regras clínicas e de escala, com CI
- [ ] DDSS gerado a partir do relatório de plantão, em texto e áudio
- [ ] Controle de hidratação com alertas por residente
- [ ] Novas ferramentas MCP: escala do dia e registro assistido de DDSS

## Autor
Matheus — supervisor de ILPI e desenvolvedor do sistema.
