# 🧼 What is **Clean Architecture**?

**Clean Architecture** is a software design pattern that separates the app into layers. The core idea is **"separation of concerns"**—every part of your code has one clear job and does not depend on UI frameworks or databases.

In Flutter, this usually looks like:

```
Presentation → Domain → Data

```

Each layer has a specific responsibility and **only depends inward**, never outward.

---

## 🧱 Layers Breakdown

---

### 1. 🎭 **Presentation Layer (UI & State Management)**

- **What it does**: Displays data to the user and receives input.
- **Technologies**: Flutter widgets, Riverpod/Bloc/Provider, etc.
- **Depends on**: **Domain** layer (uses `UseCases` to get data)

**Example**:

```dart
class LoginPage extends StatelessWidget {
  final LoginUseCase loginUseCase;

  LoginPage(this.loginUseCase);

  void _login() {
    loginUseCase.call(LoginParams(email, password));
  }
}

```

> ✅ This layer should not know how the data is fetched or stored.
> 

---

### 2. 🧠 **Domain Layer (Business Logic / Use Cases)**

- **What it does**: Contains your **core logic** — the heart of the app.
- **Components**:
    - **Entities**: Plain models like `User`, `Post`, etc.
    - **Use Cases**: Logic like `LoginUser`, `FetchPosts`
    - **Repositories (Abstract)**: Define what the app needs (not how it’s done)

**Example**:

```dart
class LoginUseCase {
  final AuthRepository repository;

  LoginUseCase(this.repository);

  Future<User> call(LoginParams params) {
    return repository.login(params.email, params.password);
  }
}

```

> ✅ This layer is independent of any framework, package, or API.
> 

---

### 3. 💾 **Data Layer (Implementation / External sources)**

- **What it does**: Handles the actual data operations — APIs, databases, etc.
- **Components**:
    - **Models**: Extend or map `Entities` to JSON.
    - **Data Sources**: API services, local storage.
    - **Repository Implementations**: Fulfill the contracts defined in Domain layer.

**Example**:

```dart
class AuthRepositoryImpl implements AuthRepository {
  final AuthRemoteDataSource remoteDataSource;

  AuthRepositoryImpl(this.remoteDataSource);

  @override
  Future<User> login(String email, String password) {
    final response = await remoteDataSource.login(email, password);
    return User.fromJson(response);
  }
}

```

---

## 🔁 Flow of Data

```
UI (Presentation) → Calls → Use Case (Domain) → Calls → Repository → Calls → API/DB (Data)

```

And the data flows **back up** through the same path.

---

## 🔄 Folder Structure Example

```
lib/
├── data/
│   ├── models/
│   ├── datasources/
│   └── repositories_impl/
├── domain/
│   ├── entities/
│   ├── usecases/
│   └── repositories/
├── presentation/
│   ├── pages/
│   └── state/

```

---

## ✅ Benefits of Clean Architecture

- 📦 Modular and testable
- 🔄 Swappable implementations (e.g., switch APIs)
- ♻️ Reusable business logic
- 👨‍🔧 Easier to maintain and scale

---

## ⚠️ When to Use It

- ✅ Great for **large or complex apps** (e.g., e-commerce, social media)
- ❌ Might be **overkill for small prototypes or simple apps**

---

Would you like a **real Flutter app example** using Clean Architecture (e.g., a login or todo app)?