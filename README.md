<div align="center">

  # 🎬 Doc's Edit — Workflow & Dashboard

  <p>
    <strong>Sistema para gerenciamento e acompanhamento em tempo real das produções de vídeo do canal.</strong>
  </p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/Status-Em_Uso-cba6f7?style=for-the-badge" alt="Status" />
    <img src="https://img.shields.io/badge/Firebase-Realtime-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
    <img src="https://img.shields.io/badge/Host-GitHub_Pages-22272e?style=for-the-badge&logo=github" alt="GitHub Pages" />
  </p>

</div>

<br />

---

<br />

## 📌 Sobre o Projeto

O **Doc's Edit** é uma plataforma/dashboard desenvolvida para profissionalizar o fluxo de trabalho entre criador e editor de vídeos. Utilizando **GitHub Pages** para o front-end e **Firebase** para banco de dados em tempo real, ele permite acompanhar o status de cada edição, prazos e metas de entregas mensais.

> 💡 *Projeto criado para resolver um problema real de gestão e aprender conceitos práticos de integração web!*

<br />

## 🔐 Acesso (login com Google)

O painel é restrito à equipe. Só entra quem estiver na lista de e-mails permitidos — qualquer outra conta Google vê a tela de login e recebe "Acesso não autorizado".

**1. Ativar o login com Google no Firebase:**
1. Abra o [console do Firebase](https://console.firebase.google.com/) e entre no projeto do painel.
2. Vá em **Authentication > Sign-in method** e ative o provedor **Google**.

**2. Liberar alguém (editor ou moderador):**
* Adicione o e-mail na constante `ALLOWED_EMAILS` no topo do script em `index.html`.
* Adicione o mesmo e-mail na lista em `firestore.rules` e publique as regras novamente (abaixo).
* Por enquanto a lista traz o e-mail de trabalho principal e dois marcadores (`editor@exemplo.com` e `moderador@exemplo.com`) — troque os marcadores pelos e-mails reais.

## 📏 Regras do Firebase

As regras do Firebase deste repositório (arquivo `firestore.rules`) permitem leitura e escrita **somente** para os e-mails da lista (`request.auth.token.email`).

Para publicar:
1. No console do Firebase, vá em **Firestore Database > Regras**.
2. Cole o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.

Enquanto as regras não forem publicadas, o painel continua com as regras antigas do banco — publique-as para o login passar a valer.

## ⚙️ Funcionalidades

- [x] Dashboard interativo para acompanhamento de status dos vídeos
- [x] Integração em tempo real com banco de dados via Firebase
- [x] Controle de metas mensais de entregas (Reels/Shorts)
- [x] Publicado e hospedado diretamente via GitHub Pages
- [x] Login com Google restrito aos e-mails da equipe
- [x] Meta mensal compartilhada no Firebase (documento `settings/tracker`, campos `count`/`total`), igual para todos os navegadores

<br />

---

<br />

## 🛠️ Tecnologias Utilizadas

<p>
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=html,css,js,firebase,github&theme=dark" alt="Tecnologias" />
  </a>
</p>

<br />

---

<br />

<div align="center">

## 👤 Autor

Desenvolvido por **ODoutorr (Doc)**.

<p>
  <a href="https://github.com/ODoutorr" target="_blank">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>

<!-- Footer Animado -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=cba6f7&height=100&section=footer" width="100%" alt="Footer" />

</div>
