# Boilerplate de Testes - SENAI

Este é um projeto boilerplate para configuração de testes automatizados utilizando Jest.

## 📋 Sobre o Projeto

Projeto base para aprendizado e implementação de testes unitários e de integração em JavaScript/Node.js utilizando o framework Jest.

## 🚀 Tecnologias

- **Node.js** - Ambiente de execução JavaScript
- **Jest** - Framework de testes JavaScript

## 📦 Instalação

1. Clone o repositório:
```bash
git clone https://github.com/danielvalmeida91/boilerplate-testes.git
cd boilerplate-testes
```

2. Instale as dependências:
```bash
npm install
```

## 🧪 Executando os Testes

Para executar os testes, utilize o comando:

```bash
npm test
```

## 📁 Estrutura do Projeto

```
testes-base/
├── node_modules/
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## 🛠️ Configuração do Jest

O projeto está configurado com Jest como framework de testes. Para personalizar a configuração, você pode criar um arquivo `jest.config.js` na raiz do projeto.

### Exemplo de configuração básica:

```javascript
module.exports = {
  testEnvironment: 'node',
  coverageDirectory: 'coverage',
  collectCoverageFrom: [
    'src/**/*.js',
    '!src/**/*.test.js'
  ]
};
```

## 📝 Como Escrever Testes

Crie arquivos de teste com a extensão `.test.js` ou `.spec.js`.

### Exemplo básico:

```javascript
// exemplo.test.js
describe('Meu primeiro teste', () => {
  test('deve somar dois números', () => {
    const resultado = 2 + 2;
    expect(resultado).toBe(4);
  });
});
```

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para abrir issues e pull requests.

## 📄 Licença

Este projeto está sob a licença ISC.

## 👨‍💻 Autor

Daniel Almeida

---

⭐ Desenvolvido como material de apoio para o SENAI
