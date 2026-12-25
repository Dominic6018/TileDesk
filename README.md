# Tiledesk

Tiledesk is an open-source customer support platform that combines live chat with AI chatbots. Customers can ask questions on your website or in a messaging app. A chatbot answers what it can, and a member of your team takes over when a person is needed.

This repository contains the files for installing Tiledesk on your own server. It brings together all the programs that make up the platform and starts them as one system, using Docker Compose or Kubernetes. It does not contain the source code of each program. The programs are downloaded as ready-made packages during installation.

## What problem does it solve?

Support teams often answer the same questions repeatedly, while customers wait or contact the business through several separate channels. Tiledesk brings these conversations into one place and automates the routine ones.

This offers three benefits:

- **Faster answers**: chatbots can reply at any time, including outside working hours.
- **People where they matter**: complex or sensitive conversations are passed to your team.
- **Control over your system**: when you host it yourself, conversations are stored on infrastructure you manage.

## Key features

### Conversations

- **Website chat**: add a chat window to your website so visitors can contact you directly.
- **Messaging channels**: connect services such as WhatsApp, Facebook Messenger and Telegram.
- **Shared workspace**: your team reads and answers customer conversations from one screen.
- **Handover**: conversations can move from a chatbot to a team member.

### Chatbots and AI

- **Visual chatbot builder**: design conversation flows by arranging blocks on a screen, without writing code.
- **Knowledge base**: let the chatbot answer from your own content, such as web pages and documents.
- **Choice of AI models**: use OpenAI, Google Gemini, Anthropic, Groq or Cohere, or connect your own models through Ollama.
- **Templates**: start from ready-made chatbot examples.

### Team management

- **Projects**: manage separate support operations in one installation.
- **Departments and groups**: direct conversations to the right people.
- **Operating hours**: set when your team is available.
- **Analytics**: review support activity and performance.

### Integration

- **API and webhooks**: connect Tiledesk to your own applications and exchange information automatically.

Some features depend on the settings and edition you use. Tiledesk also offers a commercial Enterprise edition with additional components that are not included here.

## How does it work?

1. **Ask**: a customer sends a message from your website or a connected messaging app.
2. **Receive**: the messaging system delivers it to the Tiledesk server, which opens or continues a conversation.
3. **Route**: the server applies your project settings to decide whether a chatbot or a team member should respond.
4. **Answer**: a chatbot follows the flow you designed. If a knowledge base is used, the system finds relevant content and an AI model writes a reply from it.
5. **Hand over**: if the chatbot cannot help or the customer asks for a person, the conversation can be passed to your team.
6. **Record**: messages are stored in the database so that your team can review them later.

### How the knowledge base is prepared

Your content is divided into short sections and converted into a form that can be searched by meaning. These sections are kept in a search database. When a customer asks a question, the closest sections are given to the AI model as reference material.

AI answers can still be wrong. Review important topics, and make it easy for customers to reach a person.

## System components

### Screens people use

| Component | Role |
| --- | --- |
| Dashboard | Where administrators manage projects, teams, settings and reports. |
| Design Studio | Where chatbots are built and edited. |
| Chat application | Where team members answer customers. |
| Web widget | The chat window shown on your website. |

### Services in the background

| Component | Role |
| --- | --- |
| Tiledesk server | Manages accounts, projects, conversations and the API. |
| Chat21 services | Deliver chat messages in real time. |
| Chatbot service | Runs the chatbot flows. |
| AI services | Prepare knowledge base content and find answers in it. |
| Proxy | Provides a single address for all the screens and services. |

### Data storage

| Component | Role |
| --- | --- |
| MongoDB | Stores accounts, settings, conversations and messages. |
| RabbitMQ | Passes messages and tasks between services. |
| Redis | Keeps temporary data to improve speed. |
| Qdrant | Stores knowledge base content for searching. |

The separate chatbot and AI services and Qdrant are included in the Docker Compose installation. The Kubernetes installation does not include the AI services or Qdrant, so the knowledge base needs extra setup there.

## Choosing an installation method

| Method | Best suited to |
| --- | --- |
| Docker Compose | Trying Tiledesk or running a demonstration on one computer or server. This setup is currently marked as beta. |
| Kubernetes with Helm | Larger installations that need to be adapted to your own infrastructure. |

The two methods are configured with different versions of the programs. Check the versions before moving from one to the other.

## Getting started with Docker Compose

You need a computer or server with Docker and Docker Compose.

1. Download this repository and open the docker-compose folder in a terminal.
2. Start Tiledesk.

```bash
docker compose up -d
```

3. Wait until all the services have started. The first start takes longer because the programs are downloaded.
4. Open localhost:8081 in your browser.
5. Sign in with the initial administrator account.

| Item | Initial value |
| --- | --- |
| Email | `admin@tiledesk.com` |
| Password | `superadmin` |

6. Change the administrator password immediately.

To stop Tiledesk, run the following command. Your stored data is kept.

```bash
docker compose down
```

Adding the -v option to this command deletes the main database, including conversations and accounts.

### Turning on AI

There are two ways to connect an AI model:

- **For one project**: enter the API key for your AI provider under Settings, Integrations in the dashboard.
- **For all projects**: set the GPTKEY value in the docker-compose.yml file for every service that lists it.

When you use an external AI provider, customer messages and relevant knowledge base content are sent to that provider. Your account with the provider may also be charged for this use. Reflect both in your privacy policy and budget.

### Using your own web address

Set EXTERNAL_BASE_URL to your website address and EXTERNAL_MQTT_BASE_URL to the matching address for real-time messages. Use HTTPS on any installation that customers can reach. The steps are described in docker-compose/README.md.

## Getting started with Kubernetes

You need an existing Kubernetes cluster and Helm. The default configuration recommends about 4 CPU cores and 16 GB of memory in total, plus at least 30 GB of storage for the database.

The default database storage is set to 8 GB, so increase it before installing. The name of your installation must contain the word tiledesk, for example my-tiledesk.

Follow helm/README.md for the installation steps and available settings.

## Before using it with real customers

The default settings are intended for trials and are not safe for public use. Complete these steps first:

- **Replace every default secret.** The administrator password, signing keys and access tokens in these files are publicly known. Anyone who knows them may be able to access your system.
- **Close unnecessary ports.** The Docker Compose setup opens the ports for the database and internal services. Allow outside access only to the web address your customers and team use.
- **Protect the database.** The included database does not require a password. Use a separately managed MongoDB service with sign-in enabled for live use.
- **Fix the program versions.** Some components use the newest available version, which can change without notice.
- **Set up backups, monitoring and logs.** These are not configured for you.
- **Test the full path.** Check the website chat, handover, email and AI answers before opening the service.

## License

This repository is released under the MIT license. You may use, modify and distribute it, including for commercial purposes, as long as you keep the copyright and license notice.

The programs downloaded during installation have their own licenses, which may set different conditions. Check them before modifying the programs or offering them as a service to others.

This repository is based on the Tiledesk project by Tiledesk.
