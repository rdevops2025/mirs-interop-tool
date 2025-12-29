
# MIRS - Modelo de Interoperabilidade Regional de Dados de Saúde

O **MIRS** é uma ferramenta de validação de conformidade técnica e semântica projetada para assegurar a interoperabilidade entre os sistemas da **Atenção Primária à Saúde (APS)** e a **Rede Nacional de Dados em Saúde (RNDS)**.

Este projeto é o objeto de estudo do artigo científico para a Especialização em **Transformação Digital na Saúde: Estratégias e Inovação para a Saúde 4.0**.

## 📑 Fundamentação Legal e Técnica

O desenvolvimento do MIRS é estritamente baseado no arcabouço normativo brasileiro:
* **Portaria GM/MS nº 2.073/2011:** Regulamenta o uso de padrões de interoperabilidade e informação em saúde para o SUS.
* **CPIISS:** Catálogo de Padrões de Interoperabilidade de Informações de Sistemas de Saúde.
* **HL7 V3 (PIXV3 e PDQV3):** Protocolos para gestão de identidade e cruzamento de identificadores de pacientes.
* **HL7 FHIR R4:** Padrão moderno utilizado pela RNDS para troca de mensagens clínicas (JSON).

## 🚀 Tecnologias Utilizadas (Saúde 4.0 Stack)

A arquitetura do MIRS utiliza ferramentas de ponta para garantir escalabilidade e segurança:
- **Prototipagem:** Google Stitch & Google Antigravity.
- **Frontend:** React/TypeScript (Hospedado na **Vercel**).
- **Backend & Auth:** **Supabase** (PostgreSQL com validação de usuário).
- **Versionamento:** **GitHub** com fluxos de CI/CD.

## 🛠️ Funcionalidades

- [x] **Validação PIXV3:** Verifica a estrutura XML para o Patient Identifier Cross-referencing.
- [x] **Validação PDQV3:** Valida consultas demográficas baseadas no padrão IHE.
- [x] **Checklist RNDS:** Validador sintático e semântico para recursos FHIR (Patient, Encounter, etc).
- [x] **Auditoria de Conformidade:** Registro de logs no Supabase para análise de governança digital.
- [x] **Autenticação Segura:** Gestão de acesso para técnicos e gestores de saúde.

## ⚙️ Configuração do Projeto

### Variáveis de Ambiente
Para conectar a aplicação ao backend e ao validador, configure as seguintes variáveis no seu arquivo `.env` ou no painel da Vercel:

```env
VITE_SUPABASE_URL=seu_url_do_supabase
VITE_SUPABASE_ANON_KEY=sua_chave_anon_supabase
