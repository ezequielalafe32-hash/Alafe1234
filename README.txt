GUIA PELO CELULAR
1. Extraia este ZIP.
2. Envie a pasta inteira para um repositório novo no GitHub.
3. No Render: New + > Web Service.
4. Conecte o GitHub e selecione o repositório.
5. Build Command: npm install
6. Start Command: npm start
7. Em Environment Variables, crie:
   Key: OPENAI_API_KEY
   Value: sua chave secreta da OpenAI
8. Clique em Deploy e aguarde. Abra o endereço .onrender.com.

Nunca coloque a chave em public/index.html nem a envie em mensagens.
A API é cobrada separadamente da assinatura ChatGPT.
O serviço gratuito do Render pode dormir após inatividade.
