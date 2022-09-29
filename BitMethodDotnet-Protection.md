This protection is against decompilers (`dnSpy`).
<br>Prefix instructions makes fool for decompilers which are don`t understand it.

Open `config.json` to configure

```json
{
  "Protections": [
    {
      "Name": "BitMethodDotnet",
      "Enabled": true
    }
  ],
}
```