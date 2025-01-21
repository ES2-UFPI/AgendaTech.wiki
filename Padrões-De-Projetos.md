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
## 🏛️ Padrões Estruturais

### Adapter
**Descrição**  
O padrão **Adapter** permite que interfaces incompatíveis trabalhem juntas, adaptando bibliotecas externas para serem utilizadas no sistema de maneira transparente.

**Onde foi utilizado**  
- Componentes de recorte de imagens que adaptam bibliotecas externas, como:  
  - `Cropper.js`
  - `CustomCropper.js`

**Exemplo de código**  
```jsx
<Cropper
  image={imageSrc}
  crop={crop}
  zoom={zoom}
  aspect={1}
  onCropChange={setCrop}
  onZoomChange={setZoom}
  onCropComplete={handleCropComplete}
/>
```

### Facade
**Descrição**  
O padrão **Facade** encapsula operações complexas, fornecendo uma interface simplificada para o desenvolvedor. Ele oculta a complexidade de várias operações subjacentes, permitindo que sejam chamadas de forma mais intuitiva.

**Onde foi utilizado**  
- Funções que abstraem operações complexas, como:  
  - `saveCroppedImage` no arquivo `CreateEvent.js`
  - `cropImageForRect` no arquivo `RegisterUser.js`

---

### Decorator
**Descrição**  
O padrão **Decorator** permite adicionar dinamicamente funcionalidades a um objeto sem modificar sua estrutura original. Ele é utilizado para estender a funcionalidade de componentes de forma flexível.

**Onde foi utilizado**  
- Componentes que recebem propriedades adicionais para modificar comportamento, como:  
  - `DetalhesEvento.js`, onde a propriedade `usuarioLogado` personaliza a exibição.

**Exemplo de código**  
```jsx
<DetalhesEvento usuarioLogado={usuarioLogado} />
```
## ⚙️ Padrões Comportamentais

### Observer
**Descrição**  
O padrão **Observer** permite que objetos sejam notificados automaticamente sobre mudanças de estado em outros objetos. Esse padrão promove um baixo acoplamento entre os componentes, permitindo que um ou mais observadores reajam a mudanças em um objeto observado.

**Onde foi utilizado**  
- Implementado implicitamente com `useEffect` para reagir a mudanças de estado e propriedades no componente:  
  - `DetalhesEvento.js`

**Exemplo de código**  
```jsx
useEffect(() => {
  carregarEvento();
}, [id]);
```
### Strategy
**Descrição**  
O padrão **Strategy** define uma família de algoritmos, encapsula cada um deles e permite sua intercambialidade dinamicamente. Esse padrão permite escolher a estratégia mais apropriada para diferentes contextos, promovendo maior flexibilidade e modularidade no código.

**Onde foi utilizado**  
- Aplicado em diferentes estratégias de filtro de eventos no arquivo:  
  - `Eventos.js`

**Exemplo de código**  
```javascript
if (filtro.data === 'semana') {
  const semanaFim = new Date();
  semanaFim.setDate(now.getDate() + 7);
  eventosAtualizados = eventosAtualizados.filter((evento) => {
    const eventoData = new Date(evento.data);
    return eventoData >= now && eventoData <= semanaFim;
  });
}
```
### Template Method
**Descrição**  
O padrão **Template Method** define a estrutura de um algoritmo em uma operação base, permitindo que subclasses implementem etapas específicas sem alterar a estrutura geral. Ele promove a reutilização de código ao definir uma sequência de passos que podem ser personalizados conforme a necessidade de cada implementação específica.

**Onde foi utilizado**  
- Fluxos de submissão de formulários reutilizados com pequenas variações nos arquivos:  
  - `LoginUser.js`
  - `RegisterUser.js`
  - `CreateEvent.js`

**Exemplo de código**  
```javascript
const handleSubmit = async (event) => {
  event.preventDefault();
  await enviarDados();
  limparFormulario();
};
```
## 📜 Resumo dos Padrões Utilizados

| **Categoria**      | **Padrões Utilizados**                   |
|-------------------|------------------------------------------|
| **Criacionais**    | Factory Method, Builder                 |
| **Estruturais**    | Adapter, Facade, Decorator              |
| **Comportamentais**| Observer, Strategy, Template Method     |
