# 📘 Semana 11-12 – Revisão e Projeto Prático

## 🎯 Metas
- Consolidar o aprendizado dos conceitos fundamentais de JavaScript.
- Aplicar os conhecimentos em um projeto prático voltado ao sistema e-CETESB.
- Identificar pontos fortes e áreas que ainda precisam de reforço.

---

## ✅ Revisão dos Principais Conceitos

### 🔹 Variáveis e Tipos de Dados
- `let`, `const`, `var`
- Tipos: `string`, `number`, `boolean`, `null`, `undefined`, `array`, `object`

### 🔹 Operadores e Controle de Fluxo
- Comparação: `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=`
- Lógicos: `&&`, `||`, `!`
- Condicional: `if`, `else`, `else if`

### 🔹 Arrays e Métodos
- `.length`, `.indexOf()`, `.includes()`, `.push()`, `.pop()`, `.shift()`, `.unshift()`

### 🔹 Funções
- Declarativas e Arrow Functions
- Parâmetros e retorno

### 🔹 Strings
- `.toUpperCase()`, `.toLowerCase()`, `.trim()`, `.replace()`, `.split()`, `.join()`
- `.length`

---

## 🛠️ Projeto Prático: Validação de Formulário no e-CETESB

### ✅ Objetivo
Criar um formulário HTML com validações básicas usando JavaScript, simulando um cenário real do sistema e-CETESB.

### 🧪 Exemplo de Formulário
```html
<form id="formulario">
  <input type="text" id="nome" placeholder="Nome">
  <input type="text" id="cpf" placeholder="CPF">
  <input type="text" id="email" placeholder="Email">
  <button type="submit">Enviar</button>
</form>
```

### ✅ Script de Validação
```js
document.getElementById("formulario").addEventListener("submit", function(event) {
  event.preventDefault();

  let nome = document.getElementById("nome").value.trim();
  let cpf = document.getElementById("cpf").value.trim();
  let email = document.getElementById("email").value.trim();

  let camposFaltando = [];

  if (nome === "") camposFaltando.push("nome");
  if (cpf === "") camposFaltando.push("cpf");
  if (email === "") camposFaltando.push("email");

  if (camposFaltando.length > 0) {
    alert("Preencha os campos obrigatórios: " + camposFaltando.join(", "));
  } else {
    alert("Formulário enviado com sucesso!");
  }
});
```

---

## 🧠 Checklist de Domínio

### ✅ Você consegue:
- [ ] Declarar variáveis com `let` e `const`
- [ ] Identificar e usar os tipos de dados corretamente
- [ ] Usar operadores de comparação e lógicos
- [ ] Criar condições com `if/else`
- [ ] Manipular arrays e strings
- [ ] Criar e usar funções
- [ ] Validar campos de formulários com JavaScript
- [ ] Usar o console e o "Inspecionar" para debugar scripts

---

## 🔍 Dicas para o Inspecionar
- Use `console.log()` para verificar valores em tempo real.
- Teste diferentes entradas nos campos e veja como o script responde.
- Observe erros na aba "Console" e corrija passo a passo.

---

## 📌 Atividades Finais
- [ ] Crie um formulário com pelo menos 3 campos obrigatórios.
- [ ] Implemente validação com JavaScript.
- [ ] Teste o comportamento usando o "Inspecionar".
- [ ] Marque os itens do checklist que você domina.
