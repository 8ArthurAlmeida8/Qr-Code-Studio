# QR Studio ⬛

O **QR Studio** é um gerador de QR Code moderno, rápido e altamente customizável. Funciona totalmente no lado do cliente (diretamente no seu navegador), garantindo total privacidade e velocidade. Sem necessidade de servidores ou APIs externas.

## ✨ Funcionalidades

- **Múltiplos Formatos**: 
  - 🔗 **Links/URLs**: Transforme qualquer endereço web em um QR Code.
  - 📝 **Texto Simples**: Guarde mensagens, anotações ou informações de contato.
  - 📶 **Redes Wi-Fi**: Crie um QR Code para acesso rápido à sua rede (suporta WPA/WPA2, WEP, Redes Abertas e Redes Ocultas).
- **Customização Avançada**:
  - Personalize as cores (cor do código e cor de fundo).
  - Ajuste dinâmico do tamanho e do nível de correção de erros.
  - **Logo Centralizada**: Faça upload de uma imagem ou logo (PNG com fundo transparente recomendado) para ficar no centro do QR Code, controlando o seu tamanho em tempo real.
- **Histórico Local**: Seus QR Codes gerados recentemente ficam salvos no `localStorage` do navegador para acesso rápido e fácil.
- **Opções de Exportação**:
  - Download em formato **PNG** ou **SVG**.
  - Botão para **Copiar Imagem** diretamente para a área de transferência.
- **Design Premium**: Interface Glassmorphism belíssima, responsiva e focada na experiência do usuário, baseada em um esquema de cores "Dark Forest / Sage Green".

## 🚀 Como Executar

Como o projeto é construído de forma "vanilla" (apenas HTML, CSS e JS puros), não há necessidade de instalação de dependências com Node.js, npm, ou configuração de servidores.

1. Faça o clone deste repositório:
   ```bash
   git clone https://github.com/8ArthurAlmeida8/Qr-Code-Studio.git
   ```
2. Abra o arquivo `qrcode-generator.html` diretamente no seu navegador favorito.
3. Pronto! Você já pode gerar seus QR Codes.

## 🛠️ Tecnologias Utilizadas

- **HTML5, CSS3, JavaScript (Vanilla/ES6+)**
- Tipografia: [Inter](https://fonts.google.com/specimen/Inter) (Google Fonts)
- Geração de QR: [qrcode.js](https://davidshimjs.github.io/qrcodejs/) (carregado via CDN)

## 🤝 Como Contribuir

Contribuições são sempre bem-vindas! Para contribuir:

1. Faça um *fork* do projeto.
2. Crie uma *branch* para sua modificação (`git checkout -b feature/MinhaNovaFeature`).
3. Faça o *commit* das suas alterações (`git commit -m 'Feat: adiciona nova funcionalidade X'`).
4. Faça o *push* para a branch (`git push origin feature/MinhaNovaFeature`).
5. Abra um **Pull Request**.

## 📝 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](https://opensource.org/licenses/MIT). Sinta-se livre para usar, estudar, modificar e distribuir.
