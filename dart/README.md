# Text Language API - Dart/Flutter Client

Text Language is a language detection API that detects the language of any input string, returning the full language name and its two-letter ISO 639-1 code. Send plain text passages or short snippets to identify incoming multilingual content.

[![pub package](https://img.shields.io/pub/v/apiverve_textlanguage.svg)](https://pub.dev/packages/apiverve_textlanguage)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This is the Dart/Flutter client for the [Text Language API](https://apiverve.com/marketplace/textlanguage?utm_source=dart&utm_medium=referral&utm_content=readme).

## Installation

Add this to your `pubspec.yaml`:

```yaml
dependencies:
  apiverve_textlanguage: ^1.2.7
```

Then run:

```bash
dart pub get
# or for Flutter
flutter pub get
```

## Usage

```dart
import 'package:apiverve_textlanguage/apiverve_textlanguage.dart';

void main() async {
  final client = TextlanguageClient('YOUR_API_KEY');

  try {
    final response = await client.execute({
      'text': 'Ceci est un exemple de texte. Il peut détecter la langue'
    });

    print('Status: ${response.status}');
    print('Data: ${response.data}');
  } catch (e) {
    print('Error: $e');
  }
}
```

## Response

```json
{
  "status": "ok",
  "error": null,
  "data": {
    "language": "french",
    "iso": "fr"
  }
}
```

## API Reference

- **API Home:** [Text Language API](https://apiverve.com/marketplace/textlanguage?utm_source=dart&utm_medium=referral&utm_content=readme)
- **Documentation:** [docs.apiverve.com/ref/textlanguage](https://docs.apiverve.com/ref/textlanguage?utm_source=dart&utm_medium=referral&utm_content=readme)

## Authentication

All requests require an API key. Get yours at [apiverve.com](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme).

## License

MIT License - see [LICENSE](LICENSE) for details.

---

Built with Dart for [APIVerve](https://apiverve.com?utm_source=dart&utm_medium=referral&utm_content=readme)
