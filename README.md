# flutter-api-client-starter

Clean Flutter / Dart HTTP API client starter with typed responses, timeout handling, bearer auth headers, and structured error mapping.

## Features
- **Typed JSON Helpers:** `getJson` and `postJson` return structured `Map<String, dynamic>` payloads.
- **Bearer Authentication:** Optional `token` parameter automatically attaches `Authorization: Bearer <token>`.
- **Configurable Timeouts:** Built-in `Duration` timeout (default `15s`) on every request.
- **Structured Error Mapping:** Throws `ApiException(statusCode, message)` for non-2xx HTTP responses.
- **Testable Client Injection:** Accepts an optional `http.Client` for easy unit testing and mocking.

## Setup
Add the `http` package to your `pubspec.yaml`:

```yaml
dependencies:
  http: ^1.2.0
```

Then install dependencies:

```bash
flutter pub get
```

## Usage Example
```dart
import 'lib/services/api_client.dart';

Future<void> main() async {
  final api = ApiClient(baseUrl: 'https://api.example.com');

  try {
    final profile = await api.getJson('/v1/profile', token: 'YOUR_JWT_TOKEN');
    print('User: ${profile['name']}');

    final created = await api.postJson(
      '/v1/items',
      {'title': 'Mobile Build', 'status': 'active'},
      token: 'YOUR_JWT_TOKEN',
    );
    print('Created ID: ${created['id']}');
  } on ApiException catch (e) {
    print('API error (${e.statusCode}): ${e.message}');
  }
}
```
