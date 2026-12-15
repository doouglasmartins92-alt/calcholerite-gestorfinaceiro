# CalcHolerite e Financeiro

> **Clareza e praticidade com a sua vida financeira e cálculo salarial.**

O **CalcHolerite e Financeiro** é uma aplicação web completa que reúne em um único lugar uma calculadora trabalhista detalhada (com foco na nova escala 5x2, adicional de periculosidade de 30%, horas extras, produção remunerada editável e espelho de holerite) e um painel integrado de gestão financeira pessoal (**FinControl Pro**).

Desenvolvido por **Douglas Martins** ([@douglasmartinns_](https://www.instagram.com/douglasmartinns_/)).

---

## 🎯 Objetivo

Oferecer aos trabalhadores — especialmente técnicos de telecomunicações e profissionais em regimes variáveis — **clareza e praticidade com a vida financeira**, permitindo simular com precisão o salário bruto, descontos legais e salário líquido, e enviar esse resultado diretamente para o planejamento de orçamento, controle de fatura de cartão e simulação de quitação de dívidas.

---

## ✨ Funcionalidades Principais

### 1. Calculadora Trabalhista & Holerite (CalcTelecom 5x2)
- **Regimes de Jornada (Escala 5x2):** Suporte aos divisores de transição (**210h** — 42h/sem), definitivo (**200h** — 40h/sem) e regime anterior (**220h** — 44h/sem), com cálculo automático de **Reflexo DSR** sobre variáveis.
- **Salário Base & Periculosidade:** Adicional de **30%** por lei (Art. 193 CLT) integrado à base de cálculo das horas extras, além de atalhos de piso salarial.
- **Horas Extras:** Cálculo separado por faixas (**50%**, **60% CCT** e **100%**).
- **Produção Remunerada (PP) Editável:** Cadastro livre de serviços realizados (nome, valor unitário e quantidade), com soma automática ao salário.
- **Descontos & Espelho de Holerite:** Cálculo de **INSS (12%)**, **IRRF** (com faixa de isenção até R$ 5.000,00), benefícios (VT/VR) e resumo pronto para compartilhar no WhatsApp ou imprimir.

### 2. Gestão Financeira Pessoal (FinControl Pro)
- **Integração Direta:** Importação do salário líquido calculado no holerite com um clique.
- **Orçamento & Fluxo de Caixa:** Controle de receitas, despesas essenciais e supérfluos, com barra visual de comprometimento da renda.
- **Auditoria de Fatura de Cartão:** Identificação de gastos cortáveis (supérfluos) e projeção de economia anual.
- **Simulador de Quitação de Dívidas:** Comparação automática entre os métodos **Avalanche** (maior juros primeiro) e **Bola de Neve** (menor saldo primeiro).

### 3. Backup e Privacidade
- **Armazenamento Local (`localStorage`):** Dados salvos automaticamente no navegador do usuário.
- **Backup Portátil (`.json`) e Google Drive:** Exportação/importação de arquivos de backup e sincronização individual na nuvem do próprio usuário.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagens & Web:** Java / JavaScript (ES6+), HTML5 e CSS3
- **Inteligência Artificial:** Google Gemini (apoio no desenvolvimento, estruturação de regras e interface)
- **Integrações:** Google Identity Services & Google Drive API v3 (escopo restrito `drive.file`)

---

## 🚀 Instalação e Execução (App Web)

Por ser um **App Web** leve e autossuficiente, não exige instalação complexa de servidores ou bancos de dados externos:

1. **Acesso Online:** Abra diretamente pelo link onde o aplicativo estiver hospedado (Netlify, GitHub Pages, Vercel, etc.) em qualquer navegador no celular ou computador.
2. **Instalar como Aplicativo no Celular (PWA / Atalho):**
   - Abra o link no **Chrome** (Android) ou **Safari** (iPhone).
   - Toque no menu do navegador (**⋮** ou **Compartilhar**) e selecione **"Adicionar à tela inicial"**.
3. **Execução Local:**
   ```bash
   # Clone o repositório
   git clone https://github.com/seu-usuario/calcholerite-e-financeiro.git

   # Acesse a pasta do projeto
   cd calcholerite-e-financeiro
   ```
   Abra o arquivo `index.html` no seu navegador de preferência.

---

## 📂 Estrutura do Projeto

```text
calcholerite-e-financeiro/
├── index.html          # Aplicação principal (Calculadora de Holerite + Gestão Financeira)
├── privacidade.html    # Política de Privacidade (LGPD & Google Drive)
└── README.md           # Documentação do projeto
```

---

## 👤 Autor

**Douglas Martins**  
Instagram: [@douglasmartinns_](https://www.instagram.com/douglasmartinns_/)