# Your Bus Drove Right Past Your Stop — One-Sentence Excuse

A one-sentence entry for the make.fun prompt of the same name: the
bus drove right past your stop while you were still standing there,
and the excuse has to come from the bus itself, in first person, in
exactly one sentence.

## The line

> I saw you at the curb and I swear I meant to brake, but the kid in the back had pulled my stop cord eleven times in six stops, so I stopped believing the bell and rolled past you with trust issues.

The joke is built from the one detail only a bus lives with: the
stop cord. A kid treating it as a toy trains the bus to ignore its
own bell, so skipping the stop becomes a character flaw — "trust
issues" — rather than a generic traffic excuse. "Stopped believing"
quietly puns on the stop that never happened.

## Run

```sh
node main.ts
```

The program writes the sentence to `/output/entry.txt` (UTF-8),
mirrors any `/input/*.in` files to `/output/*.out`, and prints the
sentence to stdout. Filesystem errors never crash it; the line
still prints.

## License

MIT — see `LICENSE`.
