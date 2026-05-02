# ⚡ QRfly - Gerador Dinâmico e Personalizado de QR Codes

## 📝 Descrição do Projeto
O **QRfly** é uma plataforma web moderna e imersiva desenvolvida para a criação, estilização e gerenciamento de QR Codes. Diferente de geradores estáticos, o QRfly foca na experiência do usuário (UX) e na personalização profunda, permitindo que usuários criem códigos que se alinham à identidade visual de suas marcas.

O sistema integra tecnologias de ponta para oferecer renderização em tempo real, persistência em nuvem para histórico de criações e recursos avançados de acessibilidade visual.

---

## ✨ Funcionalidades Principais
* **Customização Avançada:** Ajuste de cores, gradientes, formatos de pontos (dots) e inserção de logotipos personalizados via `qr-code-styling`.
* **Galeria de Templates:** Coleção de designs pré-configurados para agilizar o processo de criação.
* **Sincronização com Firebase:** Armazenamento seguro do histórico de QR Codes gerados, permitindo edição e recuperação posterior.
* **Modos de Acessibilidade:** Suporte nativo para alta visibilidade e filtros para diferentes tipos de daltonismo (Protanopia, Deuteranopia, Tritanopia e Acromatopsia).
* **Interface Internacionalizada:** Suporte multi-idioma utilizando `i18next`.
* **Design Responsivo e Animado:** Interface construída com Tailwind CSS 4 e animações fluidas via Framer Motion.

---

## 🚀 Tecnologias Utilizadas
### Frontend
* **React 19 & TypeScript:** Base do projeto para uma interface reativa e tipagem estática segura.
* **Vite:** Ferramenta de build de próxima geração para um desenvolvimento rápido.
* **Tailwind CSS 4:** Estilização baseada em utilitários para design moderno e responsivo.
* **Motion (Framer Motion):** Biblioteca para animações e transições de interface.

### Backend & Ferramentas
* **Firebase (Firestore):** Banco de dados NoSQL para gerenciamento de usuários e histórico de projetos.
* **Google Generative AI (@google/genai):** Integração preparada para recursos de inteligência artificial.
* **Lucide React:** Conjunto de ícones vetoriais elegantes.

---

## 📊 Estrutura de Dados
O sistema utiliza o Firestore para organizar as informações dos usuários e seus respectivos QR Codes, garantindo que as configurações de estilo sejam preservadas:
* **Coleção `qrcodes`**: Armazena o ID do proprietário, nome do projeto, configurações técnicas do QR Code, imagem de prévia e timestamp de criação.

---

## 🔧 Como Executar o Projeto

### Pré-requisitos
* Node.js (versão 18 ou superior)
* Gerenciador de pacotes npm ou yarn

### Passo a Passo
1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/profdiegocarvalho/projeto-mvp-qrcode.git](https://github.com/profdiegocarvalho/projeto-mvp-qrcode.git)
    cd projeto-mvp-qrcode
    ```

2.  **Instale as dependências:**
    ```bash
    npm install
    ```

3.  **Configure as variáveis de ambiente:**
    Crie um arquivo `.env` na raiz do projeto (baseie-se no `.env.example`) e adicione suas credenciais do Firebase:
    ```env
    VITE_FIREBASE_API_KEY=sua_chave
    VITE_FIREBASE_PROJECT_ID=seu_projeto_id
    # ... outras chaves
    ```

4.  **Inicie o servidor de desenvolvimento:**
    ```bash
    npm run dev
    ```
    O sistema estará disponível em `http://localhost:3000`.

---

## 🛠️ Scripts Disponíveis
* `npm run dev`: Inicia o ambiente de desenvolvimento com Vite.
* `npm run build`: Gera o build otimizado para produção na pasta `/dist`.
* `npm run lint`: Executa a verificação de tipos com TypeScript.

---
[Voltar ao topo](#-qrfly---gerador-dinâmico-e-personalizado-de-qr-codes)
