# 🔮 Tabuleiro de Radiestesia & Mesa Radiônica

Aplicativo web interativo desenvolvido em um único arquivo HTML, combinando **gráficos radiestésicos clássicos**, uma **Mesa Radiônica** com geometria sagrada e um **pêndulo virtual 2D com física realista**.

---

## ✨ Funcionalidades

### 1. Cinco Gráficos Selecionáveis

* **Sim / Não / Talvez**: Oráculo básico com 4 setores (*SIM*, *TALVEZ*, *NÃO* e *REFORMULE*).
* **Biômetro de Bovis**: Escala energética de 0 a 10.000+ Angströms (Å) para avaliação de vitalidade.
* **Chakras & Cores**: Os 7 centros energéticos principais (*Básico*, *Sacral*, *Plexo Solar*, *Cardíaco*, *Laríngeo*, *Frontal* e *Coronário*) com suas respectivas cores e significados.
* **Porcentagem (0–100%)**: Escala de probabilidade e intensidade em faixas de 0% a 100%.
* **Mesa Radiônica**: 8 portais/ferramentas radiônicas clássicas (*Chama Violeta*, *Espada Miguel*, *Vesica Piscis*, *Flor da Vida*, *Chama Trina*, *Antahkarana*, *Escudo / Scap* e *Abundância*), acompanhadas de geometria sagrada central (Hexagrama / Selo de Salomão).

### 2. Pêndulo Virtual com Física 2D

* **Modo Livre**: Clique e arraste o pêndulo com o mouse ou toque na tela para sentir o movimento de mola, inércia e amortecimento.
* **Modo de Consulta Automática**: Digite uma pergunta ou intenção (opcional) e clique em **Consultar Pêndulo** para que ele sintonize, oscile e se alinhe suavemente sobre a resposta, emitindo partículas de brilho.
* **Personalização de Materiais**: Escolha entre 4 acabamentos visuais:
  * **Latão** (dourado clássico)
  * **Quartzo** (cristal transparente)
  * **Ametista** (violeta)
  * **Cobre** (tom metálico quente)

### 3. Histórico da Sessão

* Registra automaticamente cada consulta realizada com horário, gráfico utilizado, pergunta/intenção, resposta obtida e descrição.
* Botão rápido para limpar o histórico quando desejar.

---

## 🚀 Como Usar

Por ser um aplicativo **single-file** (tudo em um único arquivo `index.html`), não é necessário instalar dependências nem configurar servidor:

1. Baixe ou salve o arquivo `index.html`.
2. Abra o arquivo diretamente em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).
3. Selecione o **gráfico** desejado nas abas superiores e escolha o **material do pêndulo**.
4. Interaja livremente arrastando o pêndulo no tabuleiro ou use o painel **Fazer uma Consulta**.

> **Nota:** Para carregar os estilos do Tailwind CSS e as fontes *Cinzel* e *Inter*, recomenda-se estar conectado à internet.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 Canvas API** — Renderização dos tabuleiros, geometria sagrada, corrente, pêndulo facetado e sistema de partículas.
* **JavaScript (Vanilla ES6+)** — Física de mola/amortecimento, controle de eventos de mouse e toque (`pointer`/`touch`), gerenciamento de estado e histórico.
* **Tailwind CSS (CDN)** — Layout responsivo e estilização da interface.
* **Google Fonts** — Tipografias *Cinzel* (títulos e setores) e *Inter* (interface e textos de apoio).

---

## 📁 Estrutura do Projeto

```text
.
├── index.html   # Aplicativo completo (HTML, CSS e JavaScript)
└── README.md    # Documentação do projeto
```

---

## ⚠️ Aviso

Este aplicativo é uma ferramenta interativa de radiestesia virtual voltada para **reflexão pessoal, foco e entretenimento**. As respostas do modo automático são geradas de forma aleatória no navegador.
