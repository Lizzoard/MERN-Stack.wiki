# Einführung in React

React ist eine JavaScript-Bibliothek, die von Facebook entwickelt wurde, um interaktive Benutzeroberflächen zu erstellen. Es wird vor allem für Single Page Applications (SPA) verwendet.

---

## 🔑 Wichtige Konzepte

### 1️⃣ [Komponenten](Komponenten)
- **Definition:** Wiederverwendbare Bausteine, die eine bestimmte Funktionalität oder UI enthalten.
- **Beispiel:**
  ```javascript
  function Welcome(props) {
    return <h1>Hello, {props.name}!</h1>;
  }


### 2️⃣ [State und Props](State-und-Props)
- **State:** Interne Daten eines Components, die sich verändern können.
- **Props:** Daten,die von einm übergeordneten Component weitergeben werden können.
- **Beispiele:**
  ```javascript
  function Counter() {
   const [count, setCount] = React.useState(0);
   
   return (
    <div>
      <h1>{count}</h1>
      <button onCLick={() => setCount(count + 1)}>Increment</button>
    </div>
  );}

### 🚀 Erste Schritte
1. React installieren
 ```bash
   npm create vite@latest my-app
   cd my-app
   npm start
```

2. Dateistruktur verstehen
- ```src/```: Enthält den Anwendungs-Code.
