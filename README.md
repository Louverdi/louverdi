# Louverdi — le connecteur pour votre assistant IA

*[English version below](#louverdi--the-connector-for-your-ai-assistant).*

Le connecteur Louverdi relie votre assistant IA à votre compte [Louverdi](https://louverdi.com/).
Il agit en votre nom, uniquement avec ce que vous voyez déjà sur Louverdi, et seulement quand vous
le lui demandez.

**Entreprises et particuliers.** Joignez un contrat ou décrivez votre situation, demandez à votre
assistant de l'envoyer à Louverdi, et le dossier nous arrive. Si vous avez enregistré vos réponses
de consentement sur Louverdi, il part directement ; sinon votre assistant prépare un brouillon que
vous terminez sur Louverdi. Il suit ensuite vos dossiers, vous lit leurs messages et y écrit quand
vous le lui demandez. S'il sait nous transmettre les fichiers joints à la conversation (ChatGPT le
sait), l'original est joint au dossier en votre nom ; sinon il vous donne un lien, valable 24 heures, pour le déposer sur
Louverdi.

**Professionnels inscrits sur Louverdi.** Votre assistant lit vos dossiers et leurs pièces et, quand
vous les demandez, nos listes de points : première lecture, pièces manquantes, chronologie, devis,
convention d'honoraires. Si vous l'avez autorisé en le connectant, il peut écrire un message dans le
dossier, poser une question à l'entreprise, lui demander une pièce et joindre des fichiers. Avant de
le connecter, ouvrez votre profil Louverdi, rubrique « Votre IA », et cliquez sur **Activer l'accès
IA** : sans cela, la connexion est refusée.

Il ne peut ni accepter un devis, ni payer, ni signer, ni fixer un prix, ni changer l'état d'un dossier, ni
répondre à votre place aux questions de consentement : cela se fait sur Louverdi, par vous.

## L'adresse du connecteur

```
https://mcp.louverdi.com/mcp
```

Une seule adresse, quel que soit votre assistant. La connexion passe par OAuth : votre assistant vous
envoie sur Louverdi, vous vous connectez avec votre compte Louverdi, notre page dit ce qu'il pourra
faire, et vous choisissez **Autoriser** ou **Refuser**. Aucune clé ni aucun mot de passe n'est à
copier dans votre assistant. Vous le déconnectez à tout moment dans la rubrique « Votre IA » de votre
compte Louverdi.

## Claude (testé)

Claude Pro, Max, Team ou Enterprise.

**Avec le plugin Louverdi**, qui ajoute la commande `/louverdi` (« /louverdi envoie ce contrat »,
« /louverdi où en est EDV-2026-0148 », « /louverdi chronologie EDV-2026-0148 ») :

1. Dans Claude : **Personnaliser → Plugins → Ajouter → Ajouter une marketplace**, choisissez
   **Ajouter depuis un dépôt** (pas « Parcourir les sources Anthropic » : Louverdi n'est pas dans
   cette liste), et collez `Louverdi/louverdi`.
2. Installez le plugin **Louverdi**. Activez **Synchroniser automatiquement** pour recevoir les
   mises à jour.
3. Dans l'onglet **Connecteurs** du plugin, connectez **Louverdi** : vous vous connectez à votre
   compte Louverdi et autorisez l'accès.

**Sans le plugin** : **Personnaliser → Plugins → Connecteurs → Ajouter un connecteur personnalisé**,
collez l'adresse du connecteur. Il s'affiche « Non connecté » jusqu'à ce que vous cliquiez sur **Connecter** :
connectez-vous alors à votre compte Louverdi et autorisez l'accès. Tout
fonctionne de la même façon, sans la commande `/louverdi` : demandez simplement à Claude ce que vous
voulez faire.

**Cabinets et entreprises sur Claude Team ou Enterprise.** Un propriétaire de l'organisation peut le
rendre disponible à tous : **Paramètres de l'organisation → Plugins & skills → Ajouter**, depuis une
marketplace privée qui référence ce dépôt
(`{"source": "git-subdir", "url": "https://github.com/Louverdi/louverdi.git", "path": "louverdi"}`),
puis ajouter le connecteur Louverdi dans **Paramètres de l'organisation → Connecteurs**. Chaque
personne se connecte ensuite avec son propre compte Louverdi.

**Claude Code.** `/plugin marketplace add Louverdi/louverdi` puis `/plugin install louverdi@louverdi`,
et `/mcp` pour vous connecter. Sans le plugin :
`claude mcp add --transport http louverdi https://mcp.louverdi.com/mcp`, puis `/mcp`.

## ChatGPT (testé)

Selon OpenAI (décembre 2026), les offres Business, Enterprise et Edu permettent d'ajouter un serveur
MCP personnalisé qui lit et écrit ; l'offre Pro, seulement en lecture : votre IA pourra lire vos
dossiers, mais ni en envoyer ni y écrire. Sur Business, demandez à un administrateur de l'ajouter.

1. Dans ChatGPT, ouvrez **Plugins**, cliquez sur **+** et choisissez d'ajouter un serveur MCP
   personnalisé.
2. Nommez-le `Louverdi`, collez l'adresse du connecteur, choisissez l'authentification **OAuth**,
   acceptez l'avertissement d'OpenAI sur les serveurs qu'il n'a pas vérifiés et créez-le.
3. Connectez-vous à votre compte Louverdi et autorisez l'accès.

Dans une conversation, écrivez par exemple « Envoie ceci à Louverdi » ou « Où en est mon dossier
Louverdi ? ». Les fichiers que vous joignez dans ChatGPT arrivent directement dans votre dossier.

## Autres assistants

Votre assistant peut se connecter s'il permet d'ajouter un serveur MCP distant par son adresse, avec
une connexion OAuth, sans clé ni secret à saisir :

1. Ouvrez l'endroit où votre assistant ajoute un connecteur ou un serveur MCP, souvent dans ses
   paramètres.
2. Collez l'adresse du connecteur. Si un mode de connexion est demandé, choisissez **OAuth** et
   laissez vides les champs d'identifiant et de secret.
3. Connectez-vous à votre compte Louverdi et choisissez **Autoriser**.

Nous ne l'avons pas encore essayé avec d'autres assistants que Claude et ChatGPT. Certains ne peuvent
pas encore se connecter, notamment ceux qui demandent un secret ou un identifiant de client fixe. Si
la connexion échoue, ou si notre page affiche « Application non vérifiée », rien n'est connecté :
écrivez-nous à bonjour@louverdi.com en nommant votre assistant.

## Où sont les fichiers

- `louverdi/` : le plugin Louverdi pour Claude (la marketplace est `.claude-plugin/marketplace.json`).
- `chatgpt/` : ce que nous préparons pour le répertoire d'applications de ChatGPT. Vous n'avez rien
  à en faire : dans ChatGPT, l'adresse du connecteur suffit.
- Pour tout autre assistant, il n'y a rien à installer : seulement l'adresse du connecteur.

## Ce que lit votre assistant, et qui le traite

Ce que votre assistant lit d'un dossier est traité par l'éditeur de cet assistant, selon votre propre
contrat avec lui. Pour un professionnel, les pièces restent couvertes par son secret professionnel.

---

# Louverdi — the connector for your AI assistant

The Louverdi connector links your AI assistant to your [Louverdi](https://louverdi.com/) account. It
acts in your name, only with what you already see on Louverdi, and only when you ask it to.

**Companies and individuals.** Attach a contract or describe your situation, ask your assistant to
send it to Louverdi, and the case reaches us. If you have saved your consent answers on Louverdi, it
goes straight out; otherwise your assistant prepares a draft that you finish on Louverdi. It then
follows your cases, reads you their messages and writes in them when you ask it to. If it can pass us
the files attached to the conversation (ChatGPT can), the original is attached to the case in your name; otherwise it gives
you a link, valid for 24 hours, to upload it on Louverdi.

**Professionals registered on Louverdi.** Your assistant reads your cases and their documents and,
when you ask for them, our checklists: first read, missing documents, timeline, quote, fee
agreement. If you allowed it when you connected it, it can write a message in the case, ask the
company a question, request a document from it and attach files. Before you connect it, open your
Louverdi profile, section « Your AI », and click **Turn on AI access**: without it, the connection is
refused.

It cannot accept a quote, pay, sign, set a price, change a case's stage, or answer the consent questions
for you: you do that on Louverdi, yourself.

## The connector's address

```
https://mcp.louverdi.com/mcp
```

One address, whatever your assistant. The connection uses OAuth: your assistant sends you to
Louverdi, you sign in with your Louverdi account, our page says what it will be able to do, and you
choose **Allow** or **Refuse**. There is no key and no password to copy into your assistant. You can
disconnect it at any time in the « Your AI » section of your Louverdi account.

## Claude (tested)

Claude Pro, Max, Team or Enterprise.

**With the Louverdi plugin**, which adds the `/louverdi` command (« /louverdi send this contract »,
« /louverdi where is EDV-2026-0148 », « /louverdi timeline EDV-2026-0148 »):

1. In Claude: **Customize → Plugins → Add → Add marketplace**, choose **Add from repository** (not
   « Browse Anthropic sources »: Louverdi is not in that list), and paste `Louverdi/louverdi`.
2. Install the **Louverdi** plugin. Turn on **Sync automatically** to receive updates.
3. In the plugin's **Connectors** tab, connect **Louverdi**: you sign in to your Louverdi account and
   allow access.

**Without the plugin**: **Customize → Plugins → Connectors → Add custom connector**, paste the connector's
address. It shows « Not connected » until you click **Connect**: then sign in to your Louverdi
account and allow access. Everything works the same way,
without the `/louverdi` command: just ask Claude what you want to do.

**Firms and companies on Claude Team or Enterprise.** An organisation owner can make it available to
everyone: **Organisation settings → Plugins & skills → Add**, from a private marketplace that
references this repository
(`{"source": "git-subdir", "url": "https://github.com/Louverdi/louverdi.git", "path": "louverdi"}`),
then add the Louverdi connector in **Organisation settings → Connectors**. Each person then signs in
with their own Louverdi account.

**Claude Code.** `/plugin marketplace add Louverdi/louverdi` then `/plugin install louverdi@louverdi`,
and `/mcp` to sign in. Without the plugin:
`claude mcp add --transport http louverdi https://mcp.louverdi.com/mcp`, then `/mcp`.

## ChatGPT (tested)

According to OpenAI (December 2026), Business, Enterprise and Edu plans let you add a custom MCP
server that reads and writes; the Pro plan, read only: your AI will be able to read your cases, but
not send one or write in them. On Business, ask an admin to add it.

1. In ChatGPT, open **Plugins**, click **+** and choose **Add custom MCP server**.
2. Name it `Louverdi`, paste the connector's address, choose **OAuth** authentication, accept
   OpenAI's warning about servers it has not verified and create it.
3. Sign in to your Louverdi account and allow access.

In a conversation, write for example « Send this to Louverdi » or « Where does my Louverdi case
stand? ». Files you attach in ChatGPT reach your case directly.

## Other assistants

Your assistant can connect if it lets you add a remote MCP server by its address, with an OAuth
sign-in and no key or secret to type:

1. Open the place where your assistant adds a connector or an MCP server, often in its settings.
2. Paste the connector's address. If it asks how to sign in, choose **OAuth** and leave the client
   ID and secret fields empty.
3. Sign in to your Louverdi account and choose **Allow**.

We have not yet tried it with assistants other than Claude and ChatGPT. Some cannot connect yet,
in particular those that ask for a secret or a fixed client ID. If the connection fails, or our page
shows « Application not verified », nothing is connected: write to us at bonjour@louverdi.com and
name your assistant.

## Where the files are

- `louverdi/`: the Louverdi plugin for Claude (the marketplace is `.claude-plugin/marketplace.json`).
- `chatgpt/`: what we are preparing for ChatGPT's app directory. You have nothing to do with it: in
  ChatGPT, the connector's address is enough.
- For any other assistant, there is nothing to install: only the connector's address.

## What your assistant reads, and who processes it

What your assistant reads from a case is processed by the company that makes that assistant, under
your own contract with them. For a professional, the documents remain under their professional
secrecy.
