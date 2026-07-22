# 📘 Caderno Temático: O Uso de IA Generativa na Detecção de Fraudes e Segurança Bancária

## 🎯 1. Contexto e Objetivos
Este projeto foi desenvolvido como parte do **Bootcamp Bradesco - GenAI, Dados & Cyber** na plataforma da **DIO**. 
O objetivo deste caderno é analisar como a Inteligência Artificial Generativa (GenAI) pode atuar na prevenção de fraudes financeiras e golpes de engenharia social, servindo como uma base de conhecimento confiável construída a partir do **Google NotebookLM**.

---

## 📚 2. Curadoria de Fontes
Para garantir a precisão e evitar alucinações, foram carregadas no NotebookLM as seguintes fontes abertas:
1. **Cartilha de Segurança para Internet (CERT.br):** Foco em Engenharia Social e Golpes Digitais.
2. **Relatório de Tecnologia Bancária FEBRABAN:** Tendências de IA e Cibersegurança no setor financeiro.
3. **Guia Prático da LGPD no Setor Financeiro:** Regras de proteção de dados e privacidade para clientes.

---

## 🩺 3. Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Durante os testes com o NotebookLM, foram refinadas perguntas para extrair o melhor resultado:

*   **Prompt Inicial (Vago):**
    > *"Quais são os principais golpes em bancos?"*
    * **Resultado:** Resposta muito abrangente e genérica.
*   **Prompt Refinado (Estratégico - Persona + Restrição):**
    > *"Aja como um especialista em segurança do Bradesco. Com base estritamente nas fontes fornecidas, crie uma síntese listando os 3 principais golpes de engenharia social, seu impacto e como preveni-los."*
*   **Dificuldades Encontradas ("Cicatrizes"):**
    * *Problema:* No início, a IA trazia conceitos gerais da internet fora das fontes.
    * *Solução:* Foi necessário aplicar restrições explícitas de escopo (*"com base estritamente nas fontes fornecidas"*) e usar delimitadores para garantir a ancoragem (*Grounding*) dos dados.

---

## 📝 4. Miniguia de Estudo (Entrega Final)

### Resumos Estruturados
* **Phishing e Engenharia Social:** Uso de mensagens persuasivas para roubo de credenciais. A GenAI atua detectando esses padrões linguísticos em tempo real.
* **Deepfakes e Fraudes de Voz:** Uso de IA por criminosos para simular voz/imagem. A defesa bancária utiliza modelos multimodais para identificar frequências sintéticas.
* **LGPD e Privacidade:** Uso de dados sintéticos ou anonimizados para evitar o vazamento de PII (Informações Pessoais Identificáveis).

### 📖 Glossário de Conceitos Aprendidos
* **NotebookLM:** Ferramenta da Google focada em *Grounding* (ancoragem em fontes fechadas).
* **Grounding:** Técnica que força a IA a responder apenas com base nos documentos enviados.
* **Prompt Injection:** Ataque cibernético que tenta burlar as regras internas da IA.

### 💾 Prompts Reutilizáveis para Revisão
1. *"Resuma o documento X com foco exclusivo em diretrizes de conformidade com a LGPD."*
2. *"Aja como um auditor. Crie 3 perguntas com gabarito baseadas nos relatórios anexados."*
3. *"Quais as principais diretrizes de segurança que os clientes devem adotar contra golpes de engenharia social e de que forma a IA Generativa pode atuar na mitigação desses riscos?"*
