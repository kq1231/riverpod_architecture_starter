> This starter is archived. Use [kq1231/flutter_riverpod_starter](https://github.com/kq1231/flutter_riverpod_starter) instead.

# Riverpod Architecture Starter

Start a Flutter app with the structure already decided. Clone this, rename it, and add your first feature.

It follows [Code with Andrea's Riverpod architecture](https://codewithandrea.com/articles/flutter-app-architecture-riverpod-introduction/) and carries one small counter feature through every layer, so there is always a working example to copy.

Prefer BLoC? [The same app with Cubit, use cases and get_it](https://github.com/kq1231/bloc_clean_architecture_starter) is its twin.

## What you get

- **Feature-first folders.** Each feature owns its data, domain and presentation code.
- **A startup flow that can fail safely.** Loading, error and retry live inside `MaterialApp.router`, so deep links work from the first frame.
- **Dev and prod flavors.** Each has its own name and colour, generated with [flutter_flavorizr](https://pub.dev/packages/flutter_flavorizr).
- **Typed routes** with [auto_route](https://pub.dev/packages/auto_route).
- **Hand-written providers.** There is no `riverpod_generator`, so you can read every provider as it is.
- **Notes for AI assistants.** `ARCHITECTURE.md` and the skills in `.kif/` teach a coding assistant the project's conventions.

## How a tap travels

```mermaid
flowchart LR
  W[CounterScreen] -->|increment| N[CounterProvider<br/>AsyncNotifier]
  N -->|counter.increment| D[Counter<br/>domain model]
  N -->|saveCounter| R[CounterRepository]
  N -->|AsyncValue| W
```

| Layer | Holds | Depends on |
| :-- | :-- | :-- |
| Presentation | Widgets and `AsyncNotifier` providers | Application, Domain |
| Application | Services that coordinate several repositories | Domain, Data |
| Domain | Immutable models and business rules | Nothing |
| Data | Repositories and DTOs | Domain |

Put logic as low as it will go. A rule about one model belongs in the model. Add a service only when a job needs more than one repository. The counter is simple enough to need none, so there is no application folder yet.

[ARCHITECTURE.md](ARCHITECTURE.md) has the full reference.

## Run it

You need a Flutter release with Dart 3.11.5 or newer.

```bash
git clone https://github.com/kq1231/riverpod_architecture_starter.git
cd riverpod_architecture_starter
flutter pub get
flutter run --flavor dev
```

Use `--flavor prod` for the production version.

## Make it yours

The rename script uses the macOS version of `sed`, so run it on a Mac:

```bash
./scripts/rename.sh com.mycompany.myapp "My App"
```

The script points the Dart imports at `com_mycompany_myapp`. Set `name: com_mycompany_myapp` in `pubspec.yaml` to match, update the imports in `test/`, then rebuild:

```bash
flutter clean
flutter pub get
dart run build_runner build
dart analyze
```

## Add a feature

```
lib/src/features/my_feature/
├── data/my_feature_repository.dart           interface and implementation
├── domain/my_model.dart                      immutable model and its rules
└── presentation/
    ├── my_feature_provider.dart              AsyncNotifier: load and change
    └── my_feature_screen.dart                @RoutePage() widget
```

1. Write the model, with no Flutter or Riverpod imports.
2. Write the repository, and turn DTOs into models there.
3. Write the `AsyncNotifier` that loads and changes the data.
4. Build the screen, mark it `@RoutePage()`, and add its route to `AppRouter`.
5. Run `dart run build_runner build`.

## License

MIT
