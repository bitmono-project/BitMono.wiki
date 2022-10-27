This protection is against decompilers and some tools (`dnSpy` and other forks, `ILSpy`, `dotpeek`, `Mono.Cecil`).
<br>Wrong metadata makes fool for decompilers which are don`t understand it, but Mono very well.

_In new versions of Unity this could not work, and more specifically - PE breaking with extra byte._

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