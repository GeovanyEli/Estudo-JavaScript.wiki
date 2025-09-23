# 📘 Guia Rápido de JavaScript – Semana 1

---

## 🧠 O que é JavaScript?
JavaScript é uma linguagem de programação usada para tornar páginas web **dinâmicas e interativas**.

### ✨ O que podemos fazer com JavaScript?
- Validar formulários
- Exibir/ocultar elementos (menus, modais)
- Atualizar conteúdo sem recarregar (AJAX)
- Criar animações e sliders
- Manipular o DOM (alterar textos, imagens, estilos)
- Trabalhar com arrays e objetos
- Consumir APIs (buscar e enviar dados)
- Criar aplicações web com frameworks (React, Vue, Angular)
- Automatizar tarefas (testes, preenchimento de formulários)
- Criar gráficos com Chart.js ou D3.js
- Implementar regras de negócio diretamente na página

---

## 📦 Declaração de Variáveis

### 🔹 Tipos de declaração
```js
let nome = "Carlos";     // variável mutável
const idade = 30;         // constante imutável
var cidade = "São Paulo"; // forma antiga, evite usar
```

### 🔹 Diferenças
| Tipo   | Pode mudar? | Escopo moderno? | Recomendado? |
|--------|-------------|------------------|--------------|
| `let`  | ✅ Sim       | ✅ Sim            | ✅ Sim        |
| `const`| ❌ Não       | ✅ Sim            | ✅ Sim        |
| `var`  | ✅ Sim       | ❌ Não            | ❌ Não        |

---

## 🔢 Tipos de Dados

| Tipo       | Exemplo                         | Descrição                          |
|------------|----------------------------------|-------------------------------------|
| `string`   | "Olá"                           | Texto                               |
| `number`   | 25, 3.14                        | Números                             |
| `boolean`  | true, false                     | Verdadeiro ou falso                 |
| `null`     | null                            | Valor vazio intencional             |
| `undefined`| undefined                       | Valor não definido                  |
| `array`    | ["maçã", "banana"]             | Lista de valores                    |
| `object`   | {nome: "Ana", idade: 25}       | Estrutura com propriedades          |

---

## 🗣️ Aspas e Crases

### ✅ Aspas Simples e Duplas
```js
console.log("Texto com aspas duplas");
console.log('Texto com aspas simples');
console.log("Ele disse: 'Oi!'");
console.log('Ela respondeu: "Olá!"');
```

### ✅ Template Literals (Crases)
```js
let nome = "Geovany";
console.log(`Olá, ${nome}! Bem-vindo ao JavaScript.`);
console.log(`Texto com múltiplas
linhas usando crases.`);
```

---

## 🧪 Console.log()
Usado para imprimir informações no console:
```js
console.log("Mensagem de teste");
```

---

## 🛠️ Atividades Práticas

- [ ] Criar uma página HTML simples com um script JS que exibe mensagens no console.
- [ ] Testar variáveis no console do navegador.
- [ ] Criar exemplos com `let`, `const` e diferentes tipos de dados.

---