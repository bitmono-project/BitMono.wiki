This protection is changing `call` instruction to `calli` by getting `native function pointer` etc, in decompilers (`dnSpy` and other forks, dotPeek and ILSpy is going to looks like unsafe delegate with pointer). 

_Makes calling faster than before (`optimization`)._

Open `config.json` to configure
```json
{
  "Protections": [
    {
      "Name": "CallToCalli",
      "Enabled": true
    }
  ],
}
```