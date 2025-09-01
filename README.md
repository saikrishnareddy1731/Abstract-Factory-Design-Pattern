# 🎨 Abstract Factory Design Pattern

## 📖 What is Abstract Factory?

The **Abstract Factory Pattern** is one of the most important **Creational Design Patterns**.  
It focuses on **creating families of related objects** (e.g., Buttons, Checkboxes, TextFields, etc.) **without exposing their concrete classes** to the client.

---

### 🔎 Key Points:
- It is sometimes called the **“Factory of Factories”** because it creates multiple related objects, not just one.  
- The client code is completely **decoupled from object creation logic** — it only depends on **abstract interfaces**.  
- Each **Concrete Factory** corresponds to a **family of products**:
  - `MacUIFactory` → Mac-style `Button`, `CheckBox`.
  - `WinUIFactory` → Windows-style `Button`, `CheckBox`.
- Ensures **consistency across product families** (you won’t accidentally mix Mac Button with Win Checkbox).
- It belongs to the **Creational Design Patterns** because it abstracts **how objects are created**.

---

### 🆚 Difference from Factory Method
- **Factory Method** → Creates **one product** at a time.  
- **Abstract Factory** → Creates a **group/family of related products** together.  

👉 Think of Factory Method as ordering **a pizza**, while Abstract Factory is ordering a **full meal combo** (pizza + drink + dessert).  

---

### 🧠 Why is it Needed?
Without Abstract Factory:
- Your client code would **directly instantiate objects** using `new` (e.g., `new MacButton()`).
- This makes the client **dependent on concrete classes**, harder to maintain, and harder to switch product families.  

With Abstract Factory:
- The client just asks the factory (`UIFactory`) for a product.
- The factory **decides which concrete class** to return.
- Client is **independent of concrete implementations** → only relies on abstract interfaces.

---

### 🎯 Example in Our Case
- Abstract Products → `Button`, `CheckBox` (interfaces).  
- Concrete Products → `MacButton`, `WinButton`, `MacCheckBox`, `WinCheckBox`.  
- Abstract Factory → `UIFactory` (interface).  
- Concrete Factories → `MacUIFactory`, `WinUIFactory`.  
- Client → `Application` → uses factory to create products.

---


👉 In simple words: It’s a **Factory of Factories**.  
- A **Factory Method** creates **one product**.  
- An **Abstract Factory** creates a **whole family of products**.

---

## 🏠 Real-Life Analogy
Think about **furniture sets**:  
- If you buy a "Modern" set, you get a **Modern Chair, Modern Sofa, Modern Table**.  
- If you buy a "Victorian" set, you get a **Victorian Chair, Victorian Sofa, Victorian Table**.  

You don’t mix Modern Chair with Victorian Sofa → The factory guarantees **consistency**.  

In our code example:  
- **Mac Factory** → gives **Mac Button + Mac Checkbox**.  
- **Windows Factory** → gives **Windows Button + Windows Checkbox**.  

---

## 🏗 Structure in This Project

1. **Abstract Products (Interfaces)**
   - `Button`
   - `CheckBox`

2. **Concrete Products**
   - `MacButton`, `MacCheckBox`
   - `WinButton`, `WinCheckBox`

3. **Abstract Factory**
   - `UIFactory` → declares methods to create products.

4. **Concrete Factories**
   - `MacUIFactory` → builds Mac-style products.
   - `WinUIFactory` → builds Windows-style products.

5. **Client**
   - `Application` → only depends on `UIFactory`, not on real classes.

---

## 🔄 How It Works (Flow)
1. The **client** (`Application`) asks the factory for UI elements.  
2. The **abstract factory** (`UIFactory`) defines what to create.  
3. The **concrete factories** (`MacUIFactory`, `WinUIFactory`) decide how to create them.  
4. The client uses the created objects (`paint()`), but never knows their exact type.  

👉 The client is independent of actual classes.  

---

## 📊 UML Diagram

```mermaid
classDiagram
    class UIFactory {
        <<interface>>
        +createButton() Button
        +createCheckBox() CheckBox
    }

    class MacUIFactory {
        +createButton() Button
        +createCheckBox() CheckBox
    }

    class WinUIFactory {
        +createButton() Button
        +createCheckBox() CheckBox
    }

    class Button {
        <<interface>>
        +paint()
    }

    class CheckBox {
        <<interface>>
        +paint()
    }

    class MacButton {
        +paint()
    }

    class MacCheckBox {
        +paint()
    }

    class WinButton {
        +paint()
    }

    class WinCheckBox {
        +paint()
    }

    class Application {
        -Button button
        -CheckBox checkBox
        +Application(UIFactory factory)
        +paint()
    }

    UIFactory <|.. MacUIFactory
    UIFactory <|.. WinUIFactory

    Button <|.. MacButton
    Button <|.. WinButton

    CheckBox <|.. MacCheckBox
    CheckBox <|.. WinCheckBox

    Application --> UIFactory
    MacUIFactory --> MacButton
    MacUIFactory --> MacCheckBox
    WinUIFactory --> WinButton
    WinUIFactory --> WinCheckBox
