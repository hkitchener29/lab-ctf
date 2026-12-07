# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested: ' OR '1'='1

Why it worked: My input closed the password's quote early and added OR '1'='1', which is always true, so the WHERE condition matched Bob's account without checking the real password.

First flag: CTF{single_quotes_are_a_skeleton_key}

## Admin attack

Paste just the username on the empty line between the triple backticks.

```
admin' --
```

Why it worked: My input closed the username's quote and then used -- to comment out the rest of the query, so the password check never happened and the database matched the admin row on username alone.

Admin flag: CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks?
Because the username and password are passed as separate values instead of being pasted into the SQL text, SQLite always treats them as plain data to compare, never as part of the query's structure — so quotes or -- in the input can't change what the query does.