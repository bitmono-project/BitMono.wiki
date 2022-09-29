This protection is against decompilers (`dnSpy`, `dnSpyEx`, `ILSpy`, `dotpeek`).
<br>Wrong metadata makes fool for decompilers which are don`t understand it, but Mono very well.

Open `config.json` to configure

```json
{
  "Protections": [
    {
      "Name": "BitDotNet",
      "Enabled": true
    }
  ],
}
```