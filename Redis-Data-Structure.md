# APP Data

| Key | Value |
| --- | ----- |
| secret | 24b JWT HMAC secret, generated if blank on first use |

# Games

| Key | Value |
| --- | ----- |
| game:\<uuid4 as int>:passwd | \<bcrypt password hash> |
| game:\<uuid4 as int>:players | SET: display names |
| game:\<uuid4 as int>:name | HASH: int-indexed Superstar names |
| game:\<uuid4 as int>:namestate | HASH: int-indexed (edit-player|OK|NULL) |
| game:\<uuid4 as int>:assign | HASH: int-indexed player pick |
| game:\<uuid4 as int>:eliminated | HASH: int-indexed elimination order |
| game:\<uuid4 as int>:eliminatedstate | HASH: int-indexed (edit-player|OK|NULL) |
