This protection encrypting User-strings, makes crashing when analyzing in decompilers (`dnSpy` and even forks).

Open `config.json` to configure
```json
{
  "Protections": [
    {
      "Name": "StringsEncryption",
      "Enabled": true
    }
  ],
}
```