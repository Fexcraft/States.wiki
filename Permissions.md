Starting from 1.4.0 _States_ uses the [[RuleSet]] concept.    
Most "rules" and "permissions" are configurable by any layer    
(district, municipality, state) individually!
- - - - - -
There are also some new **Forge PermissionsAPI** compatible    
permission nodes added in 1.4.0, at time of writing this, these:
- `states.admin` - OP - grants override/bypass for almost anything,
- `states.nickname.change.self` - ALL - for changing own nickname,
- `states.nickname.change.others` - OP - for chanking other's nicknames,
- `states.create-server-sign-shops` - OP - for creating [SERVER] sign shops,
- `states.mail.read.any` - OP - for opening ANY kind of mail item,
- `states.create.state` - ALL - to create a State,
- `states.create.municipality` - ALL - to create a Municipality.
- - - - - -
For more details or eventuall more up to date list, check: [Perms.class](https://github.com/Fexcraft/States/blob/1.12.2/src/main/java/net/fexcraft/mod/states/util/StatesPermissions.java#L119)