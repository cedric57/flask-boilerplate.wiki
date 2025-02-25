# 🧩 Clean Architecture - Principes de Base

## 🌟 Philosophie Fondamentale
La **Clean Architecture** (ou Architecture Propre) est un modèle architectural conçu par Robert C. Martin (Uncle Bob) qui vise à créer des systèmes :
- **Indépendants des frameworks**  
- **Testables**  
- **Indépendants de l'UI**  
- **Indépendants de la base de données**  
- **Indépendants de tout service externe**

---

## 🔑 Principes Clés

### 1. **Règle de Dépendance** (Dependency Rule)
> *"Les dépendances ne peuvent pointer que vers l'intérieur."*

- Les couches internes ne connaissent **rien** des couches externes
- Les couches externes **implémentent** les interfaces définies par les couches internes

```mermaid
flowchart TD
    Presentation --> Application
    Application --> Domain
    Infrastructure --> Domain
    Infrastructure --> Application
```

### 2. **Séparation des Préoccupations** (Separation of Concerns)
- Chaque couche a une responsabilité unique et bien définie :
  - **Domain** : Logique métier pure
  - **Application** : Flux applicatifs
  - **Infrastructure** : Détails techniques
  - **Presentation** : Interaction utilisateur

### 3. **Abstraction sur l'Implémentation**
- Les couches internes définissent des **interfaces abstraites**
- Les couches externes fournissent des **implémentations concrètes**

*Exemple* :  
```python
# Domain Layer (abstrait)
class UserRepository(ABC):
    @abstractmethod
    def save(self, user: User) -> None: ...

# Infrastructure Layer (concret)
class SQLUserRepository(UserRepository):
    def save(self, user: User) -> None:
        # Implémentation spécifique à SQL
```

### 4. **Indépendance Technologique**
- Le cœur métier (Domain) ne contient **aucune référence** à :
  - Frameworks web (Flask, Django)
  - Bases de données (SQLAlchemy, MongoDB)
  - Bibliothèques externes

### 5. **Testabilité en Isolation**
- Chaque composant peut être testé **sans dépendances externes**
- Exemple de test unitaire pour un cas d'utilisation :
```python
def test_register_user_use_case():
    # Mock du repository
    mock_repo = Mock(UserRepository)
    
    # Exécution du cas d'utilisation
    use_case = RegisterUserUseCase(mock_repo)
    result = use_case.execute("test@example.com", "password")
    
    # Vérifications
    assert result.is_success()
    mock_repo.save.assert_called_once()
```

---

## 🏗️ Structure Typique
| Couche            | Responsabilité                          | Exemple dans le projet          |
|-------------------|-----------------------------------------|----------------------------------|
| **Entities**      | Objets métier fondamentaux              | `User`, `Product`                |
| **Use Cases**     | Scénarios applicatifs                   | `RegisterUser`, `CreateOrder`    |
| **Interface Adapters** | Transformation des données          | `FlaskRoutes`, `SQLAlchemyRepo`  |
| **Frameworks & Drivers** | Outils externes                   | Flask, Redis, SMTP clients       |

---

## ✅ Pourquoi ces Principes ?
- **Évolution technologique** : Changez de base de données sans impacter le métier
- **Maintenance** : Comprendre une fonctionnalité = regarder son cas d'utilisation
- **Équipe** : Développeurs frontend/backend travaillent sur des couches distinctes
- **Résilience** : Une couche externe défaillante ne corrompt pas le système

---

## ➡️ Next Steps
- [[Couches de la Clean Architecture|Clean-Architecture-Layers]]
- [[Implémentation dans Flask|Flask-Integration-Guide]]
- [[Exemple complet de Use Case|Use-Case-Example]]