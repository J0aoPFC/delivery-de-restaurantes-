<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f141e,50:182032,100:ff5e3a&height=180&section=header&text=SaborLocal%20Delivery%20•%20G-13&fontSize=36&fontColor=ffffff&fontAlignY=38&desc=Engenharia%20de%20Requisitos%20•%20Prot%C3%B3tipo%20Multiplataforma%20(UniCEUB)&descAlignY=58&descSize=15" width="100%" alt="Banner SaborLocal Delivery G-13"/>
</div>

<div align="center">
  <a href="https://j0aopfc.github.io/delivery-de-restaurantes/" target="_blank">
    <img src="https://img.shields.io/badge/Acessar_Protótipo-j0aopfc.github.io-ff5e3a?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Acessar Protótipo"/>
  </a>
  <a href="https://j0aopfc.github.io" target="_blank">
    <img src="https://img.shields.io/badge/Portfólio-j0aopfc.github.io-0f141e?style=for-the-badge&logo=github&logoColor=white" alt="Portfólio"/>
  </a>
  <a href="https://linkedin.com/in/joaopedrofialho" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-joaopedrofialho-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:jpedro126ps4@gmail.com">
    <img src="https://img.shields.io/badge/Email-jpedro126ps4@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>
</div>

<br/>

---

## 🌐 Sobre o Projeto

Protótipo interativo de alta fidelidade desenvolvido para o **Trabalho de Conclusão da Disciplina (TCD) de Engenharia de Requisitos** — **Grupo 13 (UniCEUB)**, sob orientação do **Prof. Leonardo Pol**.

O projeto materializa os artefatos de especificação de um **Sistema Multiplataforma de Delivery Próprio para Restaurantes Locais**, reduzindo a dependência financeira de *marketplaces* terceiros por meio de três pilares: pedido direto sem taxas de comissão, programa de fidelidade por pontos e rastreamento de entrega em tempo real.

* **Integrantes (Grupo 13):** João Pedro Fialho Campos & Daniel Amorim Carvalho
* **Demo ao Vivo:** [[j0aopfc.github.io/delivery-de-restaurantes]([https://j0aopfc.github.io/delivery-de-restaurantes/](https://j0aopfc.github.io/delivery-de-restaurantes-/))](https://j0aopfc.github.io/delivery-de-restaurantes-/)

---

## ✨ Características da Interface & Requisitos Rastreados

* **Autenticação Multiplataforma (`RF01` • `RNF04`):** Tela inicial com abas alternáveis de *Entrar* e *Criar Conta*, validação de consentimento LGPD e preenchimento rápido de perfis para demonstração.
* **Catálogo e Regras de Negócio (`RF02` • `RN01`):** Bloqueio automático de restaurantes fechados ou itens esgotados no cardápio, com atualização sincronizada a partir do painel do lojista.
* **Programa de Fidelidade (`RF03` • `RF08` • `RF09` • `RN03` • `RN04`):** Cálculo de saldo, resgate de pontos com abatimento imediato no carrinho (mínimo de 200 pts) e crédito automático somente após confirmação de entrega.
* **Painel do Restaurante & App Entregador (`RF04` • `RF05` • `RF06` • `RF07` • `RN02` • `RN05`):** Fluxo sequencial de preparo (*Pendente → Em Preparo → Pronto → Saiu para Entrega → Entregue*) com telemetria GPS em tempo real e painel lateral dinâmico de rastreabilidade.

---

## 📁 Artefatos & Fluxos Integrados

* 📱 **Visão do Cliente** — Cadastro/Login, busca de restaurantes locais, carrinho com resgate de pontos, extrato de fidelidade e mapa GPS ao vivo.
* 🍳 **Painel do Restaurante** — Controle de abertura/fechamento da loja (`RN01`), pausa/ativação de itens do cardápio (`RF05`) e gestão da fila de pedidos (`RN02`).
* 🛵 **App do Entregador** — Retirada vinculada ao status *Pronto*, simulação de deslocamento em rota e confirmação de entrega que dispara o crédito de pontos (`RN03`).

---

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git"/>
  <img src="https://img.shields.io/badge/GitHub_Pages-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Pages"/>
</div>

---

## 📂 Estrutura do Repositório

```text
delivery-de-restaurantes/
├── index.html          # Protótipo interativo de alta fidelidade (Cliente, Restaurante e Entregador)
└── README.md           # Documentação do estudo de caso e rastreabilidade (Grupo 13)
```
