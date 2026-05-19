# Chatbot GoodWe — EV Challenge 2026

## Integrantes

| Nome | RM |
|---|---|
| Bruno Riquelme Coutinho Pereira | 569619 |
| Eduardo Bigoli Portela | 569897 |
| Gabriel Martins Cordeiro Rodrigues | 570497 |
| Gustavo Fondato de Souza | 573651 |
| Gustavo Martins Da Silva | 570584 |
| Lucas Lino Marques da Silva | 572863 |

---

# Introdução

Com o crescimento da utilização de veículos elétricos, aumentou também a necessidade de sistemas inteligentes capazes de gerenciar carregadores, consumo energético e monitoramento operacional em ambientes comerciais. A GoodWe, através do EV Challenge 2026, propõe soluções inteligentes para problemas relacionados à ausência de mecanismos integrados capazes de controlar potência, registrar ciclos de carregamento, gerenciar faturamento e facilitar a comunicação operacional, este projeto propõe o desenvolvimento do Chatbot GoodWe, uma solução baseada em inteligência artificial capaz de auxiliar operadores comerciais e clientes através de uma interface conversacional inteligente.

---

# Problema Abordado

Atualmente, empresas e estabelecimentos comerciais que utilizam carregadores elétricos enfrentam dificuldades relacionadas ao gerenciamento operacional.

Os principais problemas identificados são:

- falta de monitoramento centralizado;
- ausência de controle inteligente de potência;
- dificuldade na comunicação entre sistemas;
- falhas no registro de sessões;
- dificuldades no faturamento;
- ausência de informações rápidas para operadores e clientes.

Esses problemas impactam diretamente a eficiência operacional e a experiência do usuário.

---

# Persona do Chatbot

A persona escolhida para o projeto foi o operador comercial.

O chatbot foi planejado para auxiliar:

- empresas;
- estacionamentos;
- supermercados;
- shoppings;
- estabelecimentos comerciais.

O objetivo é facilitar o gerenciamento operacional dos carregadores elétricos.

---

# Perguntas que o Chatbot Deve Responder

| Pergunta | Objetivo |
|---|---|
| Existe carregador disponível? | Consultar disponibilidade |
| Qual o tempo de espera? | Consultar filas |
| Quanto custou minha sessão? | Consultar faturamento |
| Existe falha em algum carregador? | Monitorar equipamentos |
| Quantos carregamentos ocorreram hoje? | Monitoramento operacional |

---

# Tecnologia Utilizada

| Área | Tecnologia |
|---|---|
| Frontend | HTML, CSS e JavaScript |
| Backend | Python Flask |
| Banco de Dados | MySQL |
| IA Principal | OpenAI API |
| Orquestração | LangChain |
| Versionamento | GitHub |

---

# Justificativa das Tecnologias de IA

## OpenAI API

A OpenAI API foi escolhida por possuir excelente capacidade de interpretação de linguagem natural, permitindo respostas rápidas, contextualizadas e precisas.

## LangChain

O LangChain foi selecionado para organizar o fluxo do chatbot, conectar o modelo de IA ao banco de dados e facilitar futuras expansões do sistema.

---

# Proposta do Chatbot

O chatbot será utilizado para auxiliar operadores comerciais e clientes no gerenciamento dos carregadores elétricos.

As principais funções serão:

- consultar disponibilidade dos carregadores;
- informar tempo de espera;
- monitorar falhas;
- informar faturamento;
- acompanhar sessões de carregamento;
- melhorar a comunicação operacional.

---

# Estrutura do Projeto

```text
/chatbot-goodwe
│
├── README.md
│
├── docs
│   ├── modelo_teste.md
│   ├── system_prompt.md
│   └── fluxograma.png
```

---

# Conclusão

O Chatbot GoodWe foi planejado como uma solução operacional real para auxiliar empresas e estabelecimentos comerciais no gerenciamento de carregadores elétricos. A utilização de inteligência artificial permitirá respostas rápidas, melhor controle operacional e maior eficiência energética.