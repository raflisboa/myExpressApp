# myExpressApp

**Status:** Arquivado / Estudo · **Stack:** Node.js | Express | EJS | Azure · **Licença:** MIT

## Objetivo

Servir como aplicação web de teste em Express.js com templates EJS para validação de fluxos de deploy em ambiente Microsoft Azure.

## Arquitetura e tecnologias

- **Runtime e framework:** Node.js e Express.
- **Templates e estilos:** EJS e CSS estático em `public/stylesheets/`.
- **Deploy / CI:** configurações em `.azure/` e `.github/workflows/`.

## Estrutura do repositório

```text
.
├── .azure/              # Metadados de implantação no Azure
├── .github/workflows/   # Definições de workflow GitHub Actions
├── bin/                 # Ponto de entrada do servidor HTTP
├── node_modules/        # Dependências versionadas (legado)
├── public/stylesheets/  # Folhas de estilo estáticas
├── routes/              # Definições de rotas Express
├── views/               # Templates EJS
├── app.js               # Configuração principal da aplicação Express
├── LICENSE              # Licença MIT
├── package.json         # Dependências e scripts npm
├── package-lock.json    # Trava de versões npm
└── README.md            # Documentação do repositório
```

## Como executar e publicar

Para execução local a partir da raiz do projeto:

```bash
npm install
npm start
```

## Links úteis

- **Portfólio:** [raflisboa.github.io/site](https://raflisboa.github.io/site/)

## Licença e contato

Distribuído sob a licença **MIT** (consulte `LICENSE`).

- **E-mail:** rafael.lisboa0@gmail.com
- **LinkedIn:** [linkedin.com/in/raflisboa](https://www.linkedin.com/in/raflisboa/)
