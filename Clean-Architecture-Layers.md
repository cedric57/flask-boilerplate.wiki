# 🧩 Clean Architecture - Les Couches

## 📐 Structure en Oignon
La Clean Architecture organise le code en couches concentriques, comme un oignon, où **le domaine métier est au centre** et les détails techniques à la périphérie :

```mermaid
flowchart TD
    A[[1. Domain]] --> B[[2. Application]]
    B --> C[[3. Infrastructure]]
    C --> D[[4. Presentation]]
    style A fill:#4CAF50,stroke:#388E3C
    style B fill:#2196F3,stroke:#1976D2
    style C fill:#FF9800,stroke:#F57C00
    style D fill:#9C27B0,stroke:#7B1FA2
```

---

## 🎯 Couche Domain (Métier)
**Cœur immuable du système** - Contient la logique métier pure

### 🔑 Responsabilités :
- Définition des **entités métier** (classes avec comportement)
- Interfaces des **repositories**
- **Règles métier** complexes
- Exceptions métier personnalisées

### 📂 Dans votre projet :
```python
# domain/users/entities.py
class User:
    def __init__(self, email: str, password: str):
        self.email = self._validate_email(email)
        self.password = self._hash_password(password)
    
    def _validate_email(self, email: str) -> str:
        if "@" not in email:
            raise InvalidEmailError()
        return email.strip().lower()

# domain/users/repositories.py
class UserRepository(ABC):
    @abstractmethod
    def get_by_email(self, email: str) -> User: ...
```

---

## 🚦 Couche Application (Cas d'utilisation)
**Orchestrateur des flux** - Transforme les entrées utilisateur en actions métier

### 🔑 Responsabilités :
- Implémentation des **cas d'utilisation**
- Gestion des transactions
- Conversion DTO <-> Entités
- Coordination entre domain et infrastructure

### 📂 Dans votre projet :
```python
# application/users/use_cases.py
class RegisterUserUseCase:
    def __init__(self, user_repo: UserRepository):
        self.user_repo = user_repo
    
    def execute(self, email: str, password: str) -> UserDTO:
        user = User(email, password)
        if self.user_repo.exists(email):
            raise UserAlreadyExistsError()
        return UserDTO.from_entity(self.user_repo.save(user))
```

---

## 🔌 Couche Infrastructure (Implémentations)
**Adaptateurs techniques** - Implémente les interfaces du domaine

### 🔑 Responsabilités :
- Communication avec les bases de données
- Intégration de frameworks (Flask)
- Configuration externe
- Implémentation des repositories

### 📂 Dans votre projet :
```python
# infrastructure/persistence/sqlalchemy_repositories.py
class SQLUserRepository(UserRepository):
    def __init__(self, session: Session):
        self.session = session
    
    def save(self, user: User) -> User:
        db_user = UserModel(email=user.email, password_hash=user.password)
        self.session.add(db_user)
        return user

# infrastructure/web/flask_routes.py
@app.route('/users', methods=['POST'])
def create_user():
    data = request.get_json()
    use_case = RegisterUserUseCase(SQLUserRepository(db.session))
    return jsonify(use_case.execute(data['email'], data['password']))
```

---

## 🖥️ Couche Presentation (Interface Utilisateur)
**Point d'entrée externe** - Gère les interactions avec le monde extérieur

### 🔑 Responsabilités :
- Contrôleurs API REST
- Templates HTML
- Sérialisation/Validation des entrées
- Gestion des erreurs HTTP

### 📂 Dans votre projet :
```python
# presentation/controllers/user_controller.py
class UserController:
    @staticmethod
    def register(request: Request) -> Response:
        validator = UserSchema().load(request.json)
        use_case = container.get(RegisterUserUseCase)  # DI
        try:
            user_dto = use_case.execute(**validator)
            return jsonify(user_dto), 201
        except UserAlreadyExistsError:
            return jsonify({"error": "User exists"}), 409
```

---

## 🔄 Flux des Dépendances
**Règle fondamentale** : Les dépendances vont toujours vers le centre !

```python
# ✅ Correct 
Presentation -> Application -> Domain
Infrastructure -> Application -> Domain

# ❌ Interdit 
Domain -> Application
Application -> Infrastructure
```

---

## 📌 Récapitulatif
| Couche         | Technologies          | Location Projet      | Testabilité          |
|----------------|-----------------------|----------------------|----------------------|
| **Domain**     | Pure Python           | `domain/`            | Tests unitaires      |
| **Application**| Services, DTOs       | `application/`       | Tests de composants  |
| **Infrastructure** | Flask, SQLAlchemy | `infrastructure/`    | Tests d'intégration  |
| **Presentation** | Flask routes       | `presentation/`      | Tests E2E           |

---

## 💡 Pourquoi cette séparation ?
- **Évolution indépendante** des composants
- **Remplacement facile** des technologies
- **Focus métier** pendant le développement
- **Onboarding** plus rapide des nouveaux devs

---

## ➡️ Next Steps
- [[Adapters Pattern|Clean-Architecture-Adapters]]
- [[Exemple complet d'architecture|Full-Architecture-Example]]
- [[Intégration avec DDD|DDD-Integration]]