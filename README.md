# Injection de Dépendances (TP1) – Partie 1

<img width="1032" height="285" alt="image" src="https://github.com/user-attachments/assets/3d93a0a5-b5b2-461a-ba14-4712ddb675be" />

Ce projet illustre l’application de principes fondamentaux du **génie logiciel** afin de concevoir des applications **flexibles**, **maintenables** et **évolutives**.  
Il met l’accent sur le **faible couplage (Loose Coupling)**, le **principe Open/Closed (OCP)** et l’**Inversion de Contrôle (IoC)** via l’**Injection de Dépendances (DI)**.

---

## 1. Principe de conception clé : Open/Closed Principle (OCP)

Le principe **Open/Closed** stipule que les entités logicielles doivent être **ouvertes à l’extension** mais **fermées à la modification**.  
Dans ce projet, ce principe est respecté grâce à deux concepts principaux :

### A. Faible couplage (Interfaces vs classes concrètes)

Le faible couplage consiste à réduire les dépendances directes entre les classes en programmant **contre des interfaces** plutôt que des implémentations concrètes.  
Cela permet d’ajouter de nouvelles fonctionnalités sans modifier le code existant.

```java
private IDao dao; // Dépendance vers une interface et non une classe concrète