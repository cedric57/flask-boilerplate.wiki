# 🎯 Domain-Driven Design - Agrégats & Entités

## 🌟 Fondements de la Modélisation
**Entités** et **Agrégats** sont les briques de base du modèle métier en DDD. Ils encapsulent les règles métier critiques.

```mermaid
classDiagram
    class Order {
        -id: OrderId
        -status: OrderStatus
        -items: List[OrderItem]
        +add_item(Product, quantity)
        +calculate_total() Money
        +validate_stock()
    }
    
    class OrderItem {
        -product_id: ProductId
        -quantity: int
        -unit_price: Money
    }
    
    Order "1" *-- "*" OrderItem : Contient
```

---

## 🔑 Entité (Entity)
**Définition** : Objet identifiable par un ID unique, persistant à travers le temps.

### Caractéristiques :
- **Identité stable** : Survit aux changements d'attributs
- **Cycle de vie** : Gestion explicite (création/suppression)
- **Comportement riche** : Méthodes métier plutôt que getters/setters

### Exemple dans le projet (`domain/users/entities.py`) :
```python
class User:
    def __init__(self, user_id: UserId, email: str):
        self.id = user_id  # ID comme valeur objet
        self.email = email
        self._password = None
        self.failed_login_attempts = 0
    
    def set_password(self, raw_password: str):
        if len(raw_password) < 8:
            raise WeakPasswordError()
        self._password = hashlib.sha256(raw_password.encode()).hexdigest()
    
    def increment_failed_logins(self):
        self.failed_login_attempts += 1
        if self.failed_login_attempts > 3:
            self.lock_account()
```

---

## 🧱 Agrégat (Aggregate)
**Définition** : Cluster d'objets (entités + value objects) traités comme une unité cohérente.

### Règles d'Or :
1. **Root Entity** : Seul point d'accès à l'agrégat
2. **Invariants** : Règles métier maintenues à chaque opération
3. **Transactions** : Modifications atomiques

### Exemple (`domain/order_management/aggregates.py`) :
```python
class Order:
    def __init__(self, order_id: OrderId, customer_id: CustomerId):
        self.id = order_id
        self.customer_id = customer_id
        self.items: List[OrderItem] = []
        self.status = OrderStatus.DRAFT
    
    def add_item(self, product: Product, quantity: int):
        if self.status != OrderStatus.DRAFT:
            raise OrderModificationError("Order is not editable")
        
        existing = next((i for i in self.items if i.product_id == product.id), None)
        if existing:
            existing.quantity += quantity
        else:
            self.items.append(OrderItem(product.id, quantity, product.price))
        
        self._check_max_items()
    
    def _check_max_items(self):
        if len(self.items) > 15:
            raise OrderLimitExceeded("Max 15 items per order")
```

---

## 🛡️ Gardiens des Règles Métier
### Rôle des Agrégats :
1. **Validation Complexe** :
```python
def confirm_payment(self, payment: Payment):
    if payment.amount < self.total_amount():
        raise UnderpaidError()
    
    if datetime.now() > self.valid_until:
        raise OrderExpiredError()
    
    self.status = OrderStatus.PAID
```
2. **Cohérence Transactionnelle** :
```python
def cancel(self):
    self.status = OrderStatus.CANCELLED
    for item in self.items:
        item.product.restock(item.quantity)  # Maintient la cohérence stock
```

---

## 📌 Best Practices Projet
1. **Taille des Agrégats** :
   - Maximum 10-15 objets internes
   - Scinder les gros agrégats (ex: `User` ≠ `UserPreferences`)

2. **Persistance** :
   ```python
   # ❌ À éviter
   order.items.append(item)
   order_repo.save(item)  # Sauvegarde partielle
   
   # ✅ Bonne pratique
   order.add_item(item)  # Méthode d'agrégat
   order_repo.save(order)  # Sauvegarde atomique
   ```

3. **Design d'ID** :
   ```python
   # domain/common/value_objects.py
   class OrderId(UUID):
       @classmethod
       def generate(cls):
           return cls(uuid.uuid4())
   ```

---

## 🚫 Anti-Patterns Courants
| Mauvais Usage                | Conséquence                  | Solution                      |
|------------------------------|------------------------------|-------------------------------|
| Anémic Domain Model          | Logique dans les services    | Encapsulation dans les entités|
| Agrégats Géants              | Lock contention              | Découpage contextuel          |
| Références Directes entre Agrégats | Couplage fort          | Utiliser des IDs              |

---

## ✅ Checklist de Conception
- [ ] L'agrégat protège-t-il ses invariants ?
- [ ] Les méthodes sont-elles intention-revealing ?
- [ ] L'ID racine est-il immuable ?
- [ ] Les références externes utilisent-elles des IDs ?
- [ ] Les modifications passent-elles par le root ?

---

## ➡️ Prochaines Étapes
- [[Value Objects|DDD-Value-Objects]]
- [[Factories Domaines|Domain-Factories]]
- [[Pattern Repository|DDD-Repositories-Pattern]]