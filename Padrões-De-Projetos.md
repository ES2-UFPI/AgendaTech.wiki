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
