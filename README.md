# Projeto básico com Expo

Exemplo em JavaScript com Expo SDK 58 e React Native 0.88.2. A tela inicial fica em `App.js`.

## Como rodar

Use o Node.js 24 LTS a partir da versão 24.3 e o npm. No terminal, execute os comandos abaixo para baixar o projeto e instalar as versões registradas no arquivo de dependências.

```bash
git clone https://github.com/zanfolin/template-expo-vazio.git meu-app
cd meu-app
npm ci
npm start
```

Se você já baixou o projeto, abra o terminal na pasta que contém o arquivo `package.json` e comece pelo comando `npm ci`.

Para testar no celular, conecte o computador e o aparelho à mesma rede Wi-Fi. Use uma versão do Expo Go compatível com o SDK 58. No Android, leia o QR Code pelo Expo Go. No iPhone, use a câmera.

Se a rede da escola bloquear a conexão entre dispositivos, encerre o servidor com Ctrl+C e tente `npx expo start --tunnel`. Esse modo precisa de internet e pode pedir a instalação do ngrok.

Para abrir no navegador, execute `npm run web`.

## Primeiro exercício

Abra `App.js`, substitua a mensagem dentro de `<Text>` pelo seu nome e salve. Confira a mudança na tela. Depois, altere a cor de fundo em `backgroundColor`.
