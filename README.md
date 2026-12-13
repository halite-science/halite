# halite

Halite's public monorepo: lab setup, tools, and the record of what we buy and why. It's public on
purpose, so anyone can trace where the lab's equipment came from and how it was set up.

Work starts here. When something grows into its own project, it moves to its own repo, and this
README links to it.

## Layout

- `purchases/`: one folder per order (`<YYYY-MM-DD>-<vendor>/`), with what was bought, why, the
  request it came from, and the total. Addresses, order numbers and card details stay out.

## Purchases

Purchases go through a GitHub Actions environment that only the repo owner can approve, so each
order on record links to the request and the approval behind it.

## License

[MIT](LICENSE)
