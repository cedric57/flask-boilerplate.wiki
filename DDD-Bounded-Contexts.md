# 🎯 Domain-Driven Design - Bounded Contexts

## 🌐 Définition
Un **Bounded Context** (Contexte Délmité) est une frontière claire dans laquelle un modèle de domaine particulier s'applique et reste cohérent. C'est un pilier central du DDD pour gérer la complexité des grands systèmes.

```mermaid
flowchart LR
    A[E-Commerce] --> B[(Catalogue Produits)]
    A --> C{{Paiements}}
    A --> D[[Authentification]]
    style B fill:#FFEB3B,stroke:#FBC02D
    style C fill:#81C784,stroke:#4CAF50
    style D fill:#64B5F6,stroke:#1976D2
```

---

## 🧠 Pourquoi les Bounded Contexts ?
- **Éviter le Big Ball of Mud** : Empêcher le modèle de devenir un magma incohérent
- **Langage Ubiquiste** : Un vocabulaire précis dans chaque contexte
- **Équipes Autonomes** : Développement parallèle de modules indépendants
- **Évolution Ciblée** : Modifier un contexte sans impacter les autres

---

## 🔑 Concepts Clés

### 1. Langage Ubiquiste (Ubiquitous Language)
- **Dictionnaire partagé** entre devs et experts métier
- Exemple dans le contexte `OrderManagement` :
  ```python
  # ❌ Avant
  class Cart:
      def checkout(self): ...

  # ✅ Après
  class Order:
      def confirm(self): 
          # Terminologie alignée avec le métier
  ```

### 2. Context Mapping
Cartographie des relations entre contextes :
| Relation         | Description                          | Exemple Projet              |
|------------------|--------------------------------------|-----------------------------|
| **Partnership**  | Coopération égalitaire               | Paiement <-> Notification  |
| **Customer/Supplier**| Flux unidirectionnel           | Catalogue -> Panier         |
| **Conformist**   | Adoption totale d'un modèle externe  | Authentification OAuth      |

### 3. Anti-Corruption Layer (ACL)
Mécanisme de protection contre les modèles externes :
```python
# infrastructure/order_management/acl.py
class ExternalPaymentACL:
    @staticmethod
    def adapt(payment_data: dict) -> PaymentDTO:
        return PaymentDTO(
            amount=payment_data['total'],
            currency=payment_data['ccy'].upper()
        )
```

---

## 🏗️ Implémentation dans flask-boilerplate

### Structure de Fichiers
```bash
domain/
├── authentication/       # BC 1 : Gestion utilisateurs
│   ├── entities.py
│   └── services.py
├── order_management/     # BC 2 : Commandes
│   ├── aggregates.py
│   └── repositories.py
└── payment/              # BC 3 : Paiements
    └── value_objects.py
```

### Règles d'Or
1. **Pas de références directes** entre contextes
2. **Communication via :
   - **Événements de domaine** (ex: `UserRegisteredEvent`)
   - **Services d'application**
   - **DTOs spécialisés**
3. **Tests isolés** par contexte

---

## 💡 Exemple Concret : Flux de Commande
```mermaid
sequenceDiagram
    participant Front as Frontend
    participant Order as OrderManagement
    participant Payment as PaymentContext
    
    Front->>Order: POST /orders
    Order->>Payment: CreatePaymentIntent(command.total)
    Payment-->>Order: payment_id
    Order->>Order: ConfirmOrder()
    Order-->>Front: 201 Created
```

---

## 🚫 Anti-Patterns à Éviter
- **Modèle Universel** : Tenter de créer un modèle unique pour tout le système
- **Contexte Zombie** : Maintenir un contexte non aligné avec le métier réel
- **Couplage Hidden** : Dépendances implicites via la base de données
- **Hybrid Context** : Mixer des concepts métier distincts

---

## ✅ Best Practices Projet
1. Un contexte = Un dossier Python
2. Documentation contextuelle dans `CONTEXT.md`
3. Versionnement indépendant des schémas DB
4. Événements de domaine pour les interactions cross-contextes

---

## ➡️ Prochaines Étapes
- [[Aggregats & Entités|DDD-Entities-Aggregates]]
- [[Gestion des Événements|Domain-Events-Guide]]
- [[Intégration avec Clean Architecture|DDD-Clean-Integration]]