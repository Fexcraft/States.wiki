```yml
# Data Overview
DataType: Account
Type: FSMM Money/Balance Storage Object
Command: /fsmm, /money, /balance
Save Location: /config/fsmm/accounts/<type>/<id>.json
```

Accounts are a "feature" from **FSMM** (Fex's Small Money Mod)!    
It seems that unlike other mods (stand Dec.2019) it allows for    
non-player accounts!

That's a feature used by States! As you may have noticed, besides    
players also Municipalities and States have their own accounts.    
Once [[Company]]/ies will be implemented, they will also have accounts.

Various info:
- "1000" equals 1$! Remember it when transferring money, especially via commands.
- [[Sign Shops]] can be created which will deposit/withdraw directly from your account.
- Tax will be withdrawn from your player account.
- Tax will be deposited into municipality and state accounts.
- Once [[Bank]]s will be implemented along Companies, there may be banking fees!
- You can deposit money ***Items*** into your account.
- You can withdraw money ***Items*** from your account.

### Also!
FSMM allows to configure non-FSMM items (e.g. vanilla or other mods) as valid    
money items - which will work in FSMM and States!    
FSMM also allows to generate new items under the FSMM domain, but you'll have    
to make textures yourself (e.g. via resourcepack).

### And at last...
FSMM is compatible with (Forge) Votifier, you can set money rewards that go    
directly into the Account or give players valid Money Items!