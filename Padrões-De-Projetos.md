# 📘 Padrões de Projeto no Sistema

Este documento descreve os padrões de projeto identificados no sistema, detalhando sua implementação e onde foram aplicados no código. A adoção desses padrões visa melhorar a organização, reutilização e manutenção do código.

---

## 🏗️ Padrões Criacionais

### Factory Method
**Descrição**  
O padrão Factory Method é utilizado para encapsular a criação de objetos, permitindo maior flexibilidade e abstração no código.

**Onde foi utilizado**  
- Implementado indiretamente na criação e gerenciamento de estados locais utilizando `useState` nos componentes:  
  - `App.js`
  - `CreateEvent.js`
  - `RegisterUser.js`

**Exemplo de código**  
```jsx
const [usuarioLogado, setUsuarioLogado] = useState(null);
```

### Builder
**Descrição**  
O padrão **Builder** é aplicado para construir objetos complexos passo a passo, facilitando a configuração e manipulação de dados de maneira mais flexível.

**Onde foi utilizado**  
- Construção de objetos `FormData` para envio de formulários nos arquivos:  
  - `CreateEvent.js`
  - `RegisterUser.js`

**Exemplo de código**  
```javascript
const formDataToSubmit = new FormData();
Object.entries(formData).forEach(([key, value]) => {
  if (value !== null) {
    formDataToSubmit.append(key, value);
  }
});
```