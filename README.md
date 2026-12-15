# 📁 ARQUIVO 13 — O Sinal da Meia-Noite

> *"Uma experiência clara com atmosfera de arquivo confidencial."*

Projeto acadêmico desenvolvido para a avaliação prática **Evolução da Web: 1ª, 2ª e 3ª Geração** (disciplina de **Administração de Websites / Programação Front-End — Proz**). O projeto apresenta a divulgação de **O Sinal da Meia-Noite**, um encontro presencial fictício de enigmas e investigação colaborativa promovido pela organização narrativa **ARQUIVO 13**.

> ⚠️ **Aviso de Simulação:** Todos os dados apresentados neste repositório — organização, ocorrências, evento, endereço, datas e horários — são estritamente fictícios. O sistema é 100% estático e não realiza coleta, armazenamento ou envio real de dados pessoais.

---

## 🧭 Visão Geral e Evolução da Web

O projeto demonstra na prática a evolução do desenvolvimento front-end em **três versões completas e navegáveis**, mantendo a mesma identidade narrativa e conteúdo em todas as etapas:

| Versão | Diretório | Tecnologias | Características Principais |
| :--- | :--- | :--- | :--- |
| **1ª Geração (Web Estática)** | `web1.0/` | HTML5 puro | Estrutura semântica básica, títulos, parágrafos, listas, tabelas com borda nativa e links internos/externos, sem estilização CSS ou scripts. |
| **2ª Geração (Web Estilizada)** | `web2.0/` | HTML5 + CSS3 | Identidade visual escura, tipografia, espaçamentos, Box Model, layout com Flexbox, cards informativos e tabela estilizada, sem interatividade JavaScript. |
| **3ª Geração (Web Interativa)** | `web3.0/` | HTML5 + CSS3 + JS (ES6+) | Design responsivo completo (`390px+`), CSS Grid/Flexbox, acessibilidade (WCAG), filtros dinâmicos com contadores e validação de formulário em tempo real sem recarregamento. |

---

## 📂 Estrutura de Diretórios

```text
ARQUIVO_13-entrega-final/
├── web1.0/                          # 1ª Geração da Web (HTML puro)
│   ├── index.html                   # Página inicial estática
│   ├── ocorrencias.html             # Catálogo estático das 6 ocorrências
│   └── inscricao.html               # Formulário HTML básico
├── web2.0/                          # 2ª Geração da Web (HTML + CSS)
│   ├── index.html                   # Página inicial estilizada
│   ├── ocorrencias.html             # Fichas visuais de ocorrências
│   ├── inscricao.html               # Formulário estilizado
│   └── style.css                    # Folha de estilos (Flexbox e Box Model)
├── web3.0/                          # 3ª Geração da Web (HTML + CSS + JS)
│   ├── assets/
│   │   └── estacao-meia-noite.jpg   # Fotografia local (disponibilidade offline)
│   ├── index.html                   # Página principal com filtro de programação e FAQ
│   ├── ocorrencias.html             # Arquivo interativo com filtros combináveis
│   ├── inscricao.html               # Formulário com validação acessível e confirmação local
│   ├── style.css                    # Design system, Grid, responsividade e movimento reduzido
│   └── script.js                    # Lógica de filtros, contadores e validação client-side
├── planejamento.pdf                 # Documentação do projeto (personas, SMART, requisitos, MoSCoW e SEO)
└── README.md                        # Documentação técnica e roteiro de testes
```

---

## 🎯 Contexto, Público e Objetivos (`planejamento.pdf`)

* **Conceito Central:** Equilibrar uma estética de suspense e arquivo confidencial com **clareza informacional** — nenhuma informação prática essencial fica escondida atrás de enigmas.
* **Público-Alvo:** Jovens e adultos interessados em mistério, lógica e atividades colaborativas (menores de 18 anos requerem autorização de responsável).
* **Meta de Usabilidade (SMART):** Permitir que pelo menos 8 de 10 participantes identifiquem o propósito do evento, data, local fictício e concluam a solicitação simulada em até **2 minutos**, sem auxílio externo.

---

## ✨ Funcionalidades por Versão

### 🌐 `web1.0` — Web Estática
* Navegação estrutural entre as três páginas (`index.html`, `ocorrencias.html`, `inscricao.html`) e âncoras internas.
* Hierarquia semântica pura com tabelas, listas ordenadas/não ordenadas e listas de definição (`<dl>`).

### 🎨 `web2.0` — Web Estilizada
* Aplicação de identidade visual temática (tons escuros, vermelho institucional e tipografia contrastante).
* Organização em seções, cartões flexíveis (`Flexbox`), tabela estilizada e fichas de ocorrências com etiquetas de status.

### ⚡ `web3.0` — Web Interativa (Versão Principal)
* **Programação Filtrável (`index.html`):** Filtro dinâmico por dia (*Todos os dias*, *Sexta, 27/11* ou *Sábado, 28/11*) com atualização automática do contador de atividades (`role="status"`).
* **Arquivo de Ocorrências (`ocorrencias.html`):** Filtragem combinada simultânea por **Classificação** (*Fenômeno*, *Entidade*, *Anomalia de registro*) e **Situação** (*Aberto*, *Em análise*, *Arquivado*), botão de limpar filtros, estado vazio comunicativo e detalhes expansíveis (`<details>`).
* **Inscrição Simulada (`inscricao.html`):** Validação client-side completa (apelido fictício de 3 a 30 caracteres, atividade, turno e declaração), resumo dinâmico de erros com gerenciamento de foco e mensagem de confirmação personalizada sem recarregar a página.
* **Acessibilidade e Responsividade:** Suporte a *skip link*, navegação via teclado (`:focus-visible`), layout fluido testado em **390 px** sem rolagem horizontal e respeito a `@media (prefers-reduced-motion: reduce)`.

---

## 🚀 Como Executar o Projeto

Por ser uma entrega 100% estática e autossuficiente, não é necessário instalar dependências, configurar servidores ou ter acesso à internet:

1. Extraia a pasta `ARQUIVO_13-entrega-final` em seu computador.
2. Abra o arquivo `index.html` dentro da pasta desejada (`web1.0`, `web2.0` ou `web3.0`) em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).
3. Utilize o menu superior de cada versão para navegar entre **Início**, **Ocorrências** e **Inscrição**.

*(Nota: A imagem de referência está armazenada localmente em `web3.0/assets/estacao-meia-noite.jpg` e as fontes externas possuem fallbacks nativos configurados no CSS, garantindo funcionamento offline).*

---

## 🧪 Roteiro de Testes Manuais (`web3.0`)

Para validar os critérios de aceitação definidos no `planejamento.pdf`:

### 1. Página Inicial (`web3.0/index.html`)
- [ ] Selecione **Sexta, 27/11** em *Filtrar por dia* e confirme a exibição de **3 de 4 atividades**.
- [ ] Selecione **Sábado, 28/11** e confirme a exibição de **1 de 4 atividades**.
- [ ] Selecione **Todos os dias** e verifique o retorno das **4 atividades** no contador.
- [ ] Abra e feche as perguntas na seção **Perguntas frequentes (FAQ)**.

### 2. Arquivo de Ocorrências (`web3.0/ocorrencias.html`)
- [ ] Filtre por **Situação: Aberto** e confirme **2 de 6 registros**.
- [ ] Combine com **Classificação: Entidade** e confirme a mensagem de estado vazio (*nenhum registro encontrado*).
- [ ] Clique em **Limpar filtros** e confirme o retorno dos **6 registros**.
- [ ] Clique em **Ler o registro** em qualquer caso para expandir o relato completo.

### 3. Inscrição Simulada (`web3.0/inscricao.html`)
- [ ] Envie o formulário vazio: devem surgir **4 erros**, o alerta superior deve informar a quantidade e o foco deve ir automaticamente para o campo **Apelido fictício**.
- [ ] Preencha os campos gradualmente e observe o resumo de erros diminuir em tempo real.
- [ ] Preencha com dados fictícios válidos, marque a declaração e envie: a confirmação deve exibir o apelido informado, reforçar que nenhum dado foi enviado e ocorrer sem recarregamento.

### 4. Responsividade e Teclado
- [ ] Teste as três páginas da `web3.0` em largura de **390 px**, garantindo ausência de rolagem horizontal.
- [ ] Navegue apenas com a tecla `Tab` e `Enter`, validando o link *Pular para o conteúdo* e os indicadores visíveis de foco.

---

## 📸 Créditos de Mídia

* **Fotografia:** *"Railway tracks at night illuminated by bright teal lights under a dark bridge"*, por **Bruno BD**.
* **Licença:** Publicada sob a [Unsplash License](https://unsplash.com/photos/railway-tracks-at-night-with-lights-n9k4LVNyo9I) e armazenada localmente para uso offline.

---

## 👥 Equipe e Divisão de Responsabilidades

| Integrante | Responsabilidades Principais |
| :--- | :--- |
| **Thiago Correia Capocasali Silveira** | Planejamento (`planejamento.pdf`), levantamento de requisitos, SEO, arquitetura HTML e redação de conteúdo. |
| **Matheus Feitoza de Castro** | Estilização CSS, responsividade, interatividade em JavaScript e execução de testes. |
| **Ambos os Integrantes** | Desenvolvimento das três gerações (`web1.0`, `web2.0`, `web3.0`), revisão de acessibilidade, documentação (`README.md`) e apresentação. |
