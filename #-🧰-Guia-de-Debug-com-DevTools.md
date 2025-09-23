# 🧰 Guia de Debug com DevTools – Sistema e-CETESB

## 🎯 Objetivo
Aprender a usar o DevTools para:
- Identificar erros em scripts JavaScript.
- Verificar valores de campos e variáveis.
- Testar lógicas diretamente no navegador.
- Analisar o comportamento dos formulários.

---

## 🧭 Acessando o DevTools

### ✅ Como abrir:
- Clique com o botão direito na página → **Inspecionar**.
- Ou pressione `F12` ou `Ctrl + Shift + I`.

---

## 🧩 Principais Abas do DevTools

### 1. **Elements (Elementos)**
- Visualiza o **HTML da página**.
- Permite **editar o conteúdo** e **atributos** dos elementos.
- Útil para verificar se um campo está visível, habilitado ou com atributos como `required`.

### 2. **Console**
- Exibe **erros de JavaScript**.
- Permite **executar comandos JS** diretamente.
- Ideal para testar variáveis, funções e ver mensagens com `console.log()`.

### 3. **Sources**
- Mostra os **arquivos JS carregados**.
- Permite **colocar breakpoints** para pausar a execução e analisar passo a passo.
- Muito útil para entender scripts complexos.

### 4. **Network**
- Exibe todas as **requisições feitas pela página** (APIs, arquivos, etc.).
- Permite verificar se uma chamada está retornando erro (ex.: 404, 500).
- Útil para analisar integrações e payloads.

---

## 🧪 Exemplos Práticos no e-CETESB

### 🔍 Verificar valor de campo
```js
document.getElementById("cpf").value
```
Use no console para ver o valor atual do campo CPF.

### 🧪 Testar lógica de validação
```js
let cpf = document.getElementById("cpf").value.trim();
if (cpf === "") {
  console.log("CPF não preenchido");
}
```

### 🐞 Identificar erro de script
- Vá na aba **Console** e veja se há mensagens em vermelho.
- Clique no erro para ver **em qual linha** do script ele ocorreu.
- Use `console.log()` para imprimir variáveis e entender o fluxo.

### ⏸️ Usar Breakpoints
1. Vá na aba **Sources**.
2. Encontre o script desejado.
3. Clique na linha onde quer pausar.
4. Recarregue a página ou execute a ação.
5. A execução vai parar ali e você poderá ver o valor de cada variável.

---

## 🧠 Dicas de Ouro
- Sempre **limpe o console** antes de testar (`Ctrl + L`).
- Use `console.log()` para **acompanhar o fluxo** do script.
- Teste **condições e funções** diretamente no console.
- Use o **Network** para ver se os dados estão sendo enviados corretamente.
- Use o **Elements** para verificar se o campo está com atributos corretos (`disabled`, `required`, etc.).

---

## ✅ Atividades para Praticar
- [ ] Abrir o DevTools e navegar pelas abas.
- [ ] Usar o console para verificar valores de campos.
- [ ] Criar um `console.log()` em um script e ver o resultado.
- [ ] Simular um erro e identificar no console.
- [ ] Colocar um breakpoint e analisar o fluxo de execução.