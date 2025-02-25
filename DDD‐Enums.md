# 🎯 Domain-Driven Design - Enums

## 🧭 Définition
Les **Enums** sont des types spéciaux représentant un ensemble fixe de valeurs métier significatives. Contrairement aux enums techniques, ils encapsulent des concepts métier et peuvent contenir de la logique.

```mermaid
classDiagram
    class OrderStatus {
        <<enumeration>>
        DRAFT
        VALIDATED
        SHIPPED
        CANCELLED
        +can_transition_to(target: OrderStatus) bool
    }
```

---

## 🔑 Caractéristiques Clés
1. **Sémantique Métier** : Noms explicites alignés avec le vocabulaire métier
2. **Comportement Rich** : Méthodes métier associées aux valeurs
3. **Validation Intégrée** : Contrôle des transitions d'état
4. **Immuabilité** : Valeurs fixes définies au compile-time

---

## 💡 Exemple Concret : OrderStatus
```python
# domain/order_management/enums.py
from enum import Enum

class OrderStatus(Enum):
    DRAFT = 'draft'
    VALIDATED = 'validated'
    SHIPPED = 'shipped'
    CANCELLED = 'cancelled'
    
    def can_transition_to(self, target_status: 'OrderStatus') -> bool:
        transitions = {
            OrderStatus.DRAFT: [OrderStatus.VALIDATED, OrderStatus.CANCELLED],
            OrderStatus.VALIDATED: [OrderStatus.SHIPPED],
            OrderStatus.SHIPPED: [],
            OrderStatus.CANCELLED: []
        }
        return target_status in transitions[self]
    
    def is_final(self) -> bool:
        return self in [OrderStatus.SHIPPED, OrderStatus.CANCELLED]

# Usage dans l'agrégat Order
class Order:
    def validate(self):
        if self.status != OrderStatus.DRAFT:
            raise InvalidOrderTransitionError()
        self.status = OrderStatus.VALIDATED
```

---

## 📌 Best Practices Projet
1. **Nommage Explicite** :
   ```python
   # ❌ À éviter
   class State(Enum):
       A = 1
       B = 2
   
   # ✅ Bonne pratique
   class SubscriptionPlan(Enum):
       FREE = 'free'
       PRO = 'professional'
       ENTERPRISE = 'enterprise'
   ```

2. **Encapsulation du Comportement** :
   ```python
   class UserRole(Enum):
       CUSTOMER = 'customer'
       ADMIN = 'admin'
       MANAGER = 'manager'
       
       def has_permission(self, permission: str) -> bool:
           permissions = {
               UserRole.CUSTOMER: ['read'],
               UserRole.ADMIN: ['read', 'write', 'delete'],
               UserRole.MANAGER: ['read', 'write']
           }
           return permission in permissions[self]
   ```

3. **Sérialisation Métier** :
   ```python
   class PaymentMethod(Enum):
       CREDIT_CARD = 'cc'
       PAYPAL = 'pp'
       BANK_TRANSFER = 'bt'
       
       def display_name(self) -> str:
           return {
               PaymentMethod.CREDIT_CARD: "Carte de crédit",
               PaymentMethod.PAYPAL: "PayPal",
               PaymentMethod.BANK_TRANSFER: "Virement bancaire"
           }[self]
   ```

4. **Validation des Entrées** :
   ```python
   @classmethod
   def parse(cls, value: str) -> 'OrderStatus':
       try:
           return cls(value.lower())
       except ValueError:
           raise InvalidStatusError(f"Statut invalide: {value}")
   ```

---

## 🚫 Anti-Patterns Courants
| Mauvais Usage                | Problème                          | Solution                      |
|------------------------------|-----------------------------------|-------------------------------|
| Utiliser des strings brutes  | Perte de sécurité et de sens      | Convertir tôt en Enum         |
| Logique métier externe       | Duplication et incohérence        | Méthodes dans l'Enum          |
| Valeurs techniques           | Fuite d'implémentation            | Mapping dans l'infrastructure |

---

## ✅ Quand Utiliser un Enum ?
- [x] Ensemble fini de valeurs connues
- [x] Comportement dépendant de la valeur
- [x] Validation nécessaire des entrées
- [x] Documentation vivante du domaine

---

## 🔄 Comparaison : Enum Technique vs Métier
| Critère           | Enum Technique          | Enum Métier               |
|-------------------|-------------------------|---------------------------|
| **Localisation**  | Couche Infrastructure   | Couche Domain             |
| **Contenu**       | Valeurs techniques      | Concepts métier           |
| **Méthodes**      | Aucune                  | Logique métier            |
| **Exemple**       | `HTTPStatus.OK`         | `OrderStatus.VALIDATED`   |

---

## ➡️ Intégration avec Autres Concepts
1. **Value Objects** :
   ```python
   class ShippingAddress:
       def __init__(self, country: CountryEnum, ...):
           self.country = country
   ```

2. **Aggrégats** :
   ```python
   class Order:
       def cancel(self):
           if self.status.can_transition_to(OrderStatus.CANCELLED):
               self.status = OrderStatus.CANCELLED
   ```

3. **Services** :
   ```python
   class NotificationService:
       def send_for_status(self, status: OrderStatus):
           if status == OrderStatus.SHIPPED:
               self.send_shipping_notification()
   ```

---

## ✅ Checklist de Conception
- [ ] Les valeurs sont-elles alignées avec le langage métier ?
- [ ] Les transitions d'état sont-elles contrôlées ?
- [ ] L'énumération est-elle dans la couche Domain ?
- [ ] Les méthodes métier sont-elles encapsulées ?
- [ ] Existe-t-il un mapping clair vers/des couches externes ?

---

## ➡️ Prochaines Étapes
- [[Value Objects|DDD-Value-Objects]]
- [[State Pattern|Domain-State-Pattern]]
- [[Validation de Domaine|Domain-Validation]]