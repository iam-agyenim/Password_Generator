# Password Generator

A short Python script: you choose how many letters, numbers and symbols you
want, and it prints a random password that mixes them.

`TODO(you):` say when and for what (course, tutorial) you wrote it.

## Run it

```bash
python3 Password.py
```

```
Password Generator

Enter the number of letters you want: 4
Enter the number of Numbers you want: 3
Enter the number of symbols you want: 2
```

It picks that many random characters from each list, puts them in one list,
shuffles it with `random.shuffle`, and prints the result.

## Limits (found by reading the code)

- **Not for real passwords.** It uses Python's `random` module, which is
  predictable if someone knows its internal state. Python's `secrets`
  module is the one meant for passwords and tokens.
- **The letter list has gaps.** It has no `h`, only one capital letter (`L`),
  and a missing comma (`"m" "n"`) joins `m` and `n` into one item, `"mn"`.
  So a "letter" can add two characters, and `m` or `n` never appear alone.
- Typing something that is not a whole number crashes the script
  (`int(input(...))` with no error handling).
