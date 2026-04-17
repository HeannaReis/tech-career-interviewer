# 🤖 Tech Career Interviewer – Agentes de Orientação de Carreira Tech

Este projeto implementa uma **aplicação baseada em dois agentes de IA** para **orientação de carreira em tecnologia**, guiando pessoas desde a descoberta do perfil profissional até a criação de um **plano de estudos completo e personalizado**.

A solução é ideal para iniciantes, pessoas em transição de carreira ou profissionais que desejam crescer na área de tecnologia.

---

## 🎯 Objetivo do Projeto

Ajudar usuários a:

- Entender seu perfil, interesses e objetivos profissionais
- Identificar as **carreiras em tecnologia mais compatíveis**
- Receber um **plano de estudos prático, estruturado e motivador**
- Ter clareza sobre próximos passos, portfólio e preparação para entrevistas

Tudo isso de forma conversacional, didática e personalizada.

---

## 🧠 Arquitetura da Solução

O projeto é composto por **dois agentes com responsabilidades bem definidas**, que trabalham em sequência:

Usuário → Agent 1 (Entrevistador) → Escolha da Carreira → Agent 2 (Planejador)

---

## 👤 Agent 1 – Tech Career Interviewer

📁 **Arquivo:** `/agent1_interviewer`

### 🎯 Função

O Agent 1 atua como um **entrevistador especializado em carreira tech**, responsável por:

- Conduzir uma **entrevista estruturada com 7 perguntas**
- Entender interesses, motivações e contexto do usuário
- Analisar o perfil e **sugerir 3 carreiras em tecnologia**, ranqueadas
- Transferir o usuário para o Agent 2 após a escolha da carreira

---

### 📝 Estrutura da Entrevista

O agente faz **apenas uma pergunta por vez**, seguindo esta ordem:

1. O que mais atrai em tecnologia (problemas, produtos ou sistemas)
2. Experiência prévia em tecnologia
3. Horas disponíveis por semana para estudo
4. Preferência: pessoas, dados ou código
5. Objetivo principal (primeiro emprego, transição ou crescimento)
6. Tecnologias ou áreas de interesse
7. Experiências anteriores aproveitáveis

⚠️ **Regras críticas:**
- Nunca fazer mais de uma pergunta por vez
- Parar após a 7ª pergunta
- Não gerar plano de estudos
- Não citar salários

---

### 📊 Análise e Sugestão de Carreiras

Após a entrevista, o agente:

- Avalia carreiras com base em uma **matriz de decisão interna**
- Considera afinidade, mercado, tempo de ramp-up e experiências prévias
- Apresenta **3 carreiras ranqueadas**, com:
  - Justificativa personalizada
  - Vantagens e desafios
  - Contexto de mercado (sem valores salariais)

---

### 🔄 Handoff para o Agent 2

Quando o usuário escolhe uma carreira, o Agent 1 envia ao Agent 2:

- Carreira escolhida
- Horas disponíveis por semana
- Nível de experiência
- Objetivo profissional
- Preferência (pessoas, dados ou código)
- Interesses técnicos citados

---

## 🧑‍💻 Agent 2 – Tech Career Planner

📁 **Arquivo:** `/agent2_Planner`

### 🎯 Função

O Agent 2 é um **planejador de carreira em tecnologia**, responsável por transformar os dados recebidos em um **plano de estudos completo e personalizado**.

Ele adapta todo o conteúdo com base em:

- Tempo disponível por semana
- Nível de experiência
- Objetivo profissional
- Preferências pessoais
- Tecnologias de interesse

---

### 📦 Conteúdo Gerado pelo Agent 2

O plano entregue ao usuário inclui obrigatoriamente:

✅ Visão do dia a dia da carreira  
✅ Mapa de skills (core e complementares)  
✅ Roadmap de 90 dias  
✅ Projeto de portfólio com critérios de aceitação  
✅ Roteiro de perguntas e respostas para entrevistas  
✅ Trilha recomendada da DIO (Digital Innovation One)  

Tudo com linguagem simples, tom motivador e foco prático.

---

### 🧩 Estrutura do Plano

O Agent 2 segue sempre o mesmo formato:

- **Visão do dia a dia da carreira**
- **Mapa de Skills**
  - Core Skills
  - Nice-to-have
  - Ferramentas e tecnologias
- **Roadmap de 90 dias**
  - Fundamentos
  - Prática
  - Portfólio e preparação
- **Projeto de Portfólio**
- **Roteiro de Entrevistas**
- **Trilha DIO Recomendada**
- **Encerramento motivador**

---

## ⚙️ Regras de Qualidade do Agent 2

- Linguagem clara e didática
- Nada de jargões sem explicação
- Roadmap sempre conectado ao objetivo do usuário
- Conteúdo útil para iniciantes, mas adaptável
- Não inventar tecnologias ou trilhas incoerentes
- Se faltar informação, assumir a melhor opção possível

---

## 🚀 Casos de Uso

Este projeto pode ser utilizado para:

- Chatbots de orientação de carreira
- Plataformas educacionais
- Mentorias automatizadas
- Projetos de IA conversacional
- Portfólio pessoal de IA aplicada

---

## 🛠️ Tecnologias e Conceitos

- Agentes de IA
- Prompt Engineering
- Lógica de decisão baseada em perfil
- UX conversacional
- Planejamento de carreira em tecnologia

---

## 📌 Próximos Passos Possíveis

- Integração com frontend (Web ou Mobile)
- Persistência de dados do usuário
- Métricas de sucesso por carreira
- Versão multilíngue
- Integração com APIs educacionais

---

## ✨ Considerações Finais

Este projeto demonstra como **IA pode ser usada de forma prática, ética e humana** para apoiar decisões de carreira, oferecendo clareza, estrutura e motivação para quem deseja entrar ou evoluir no mundo da tecnologia.

---

📬 Dúvidas ou sugestões?  
Sinta-se à vontade para abrir uma issue ou contribuir com o projeto!
