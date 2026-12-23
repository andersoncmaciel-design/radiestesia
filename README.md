# 🔮 Tabuleiro de Radiestesia • Pêndulo Virtual

Uma aplicação web interativa que simula um **Tabuleiro de Radiestesia** com gráficos clássicos e um **pêndulo virtual com física realista**. Ideal para reflexão, foco e entretenimento, tudo em um único arquivo HTML responsivo e elegante.

---

## ✨ Funcionalidades

* **Física Realista do Pêndulo**: Interaja livremente clicando/tocando e arrastando o pêndulo sobre o tabuleiro para sentir sua oscilação, inércia, amortecimento e rastro de energia.
* **Consulta Automática (Oráculo)**: Digite uma pergunta ou intenção (opcional) e clique em **Consultar Pêndulo** para que ele execute uma oscilação gradual de sintonia até se alinhar à resposta sorteada, com destaque visual e efeito de partículas.
* **4 Gráficos Radiestésicos**:
  * **Sim / Não / Talvez**: Oráculo básico (*Sim*, *Talvez*, *Não*, *Reformule*).
  * **Biômetro de Bovis**: Escala em Unidades Angström (de *0–2.000* até *10.000+*).
  * **Chakras & Cores**: Os 7 centros energéticos principais (*Básico*, *Sacral*, *Plexo Solar*, *Cardíaco*, *Laríngeo*, *Frontal*, *Coronário*).
  * **Porcentagem (0–100%)**: Escala de probabilidade de *0%* a *100%*.
* **4 Materiais para o Pêndulo**:
  * **Latão Dourado**
  * **Quartzo Transparente**
  * **Ametista**
  * **Cobre**
* **Histórico da Sessão**: Registra automaticamente o horário, o gráfico utilizado, a pergunta feita e a resposta obtida, com opção de limpar o histórico a qualquer momento.
* **Interface Responsiva e Temática**: Design místico em tons escuros e dourados, compatível com desktop e dispositivos móveis (suporte a eventos de mouse e *touch*).

---

## 🛠️ Tecnologias Utilizadas

* **HTML5 & Canvas API**: Renderização dos gráficos radiestésicos, geometria sagrada, física do pêndulo, rastro luminoso e partículas.
* **CSS3 & [Tailwind CSS](https://tailwindcss.com/) (CDN)**: Estilização moderna, responsiva, efeitos de brilho (*glow*) e *backdrop-blur*.
* **JavaScript (Vanilla)**: Lógica de estado, física de mola/amortecimento, animação via `requestAnimationFrame` e gerenciamento de histórico.
* **Google Fonts**: Fontes `Cinzel` (títulos e rótulos do tabuleiro) e `Inter` (interface).

---

## 🚀 Como Usar

Por ser um projeto **single-file** (arquivo único), não é necessário instalar dependências ou rodar servidores locais:

1. Baixe ou clone este repositório.
2. Abra o arquivo `Tabuleiro de Radiestesia (1).html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).
3. *(Opcional)* Para carregar corretamente o Tailwind CSS e as fontes do Google Fonts, certifique-se de estar conectado à internet.

### Controles

* **Modo Livre**: Clique e arraste (ou toque e arraste) o pêndulo em qualquer direção e solte-o para observá-lo oscilar.
* **Fazer uma Consulta**: Selecione o gráfico desejado, digite sua pergunta no campo lateral (ou deixe em branco para consulta silenciosa) e clique em **Consultar Pêndulo**.
* **Resetar**: Centraliza e para o pêndulo imediatamente.
* **Trocar Material**: Utilize o seletor no canto superior direito para alterar a aparência do cristal e da corrente.

---

## ⚠️ Aviso

Esta é uma ferramenta interativa de radiestesia virtual desenvolvida para fins de **reflexão, foco e entretenimento**. As respostas geradas no modo automático são selecionadas de forma aleatória.
