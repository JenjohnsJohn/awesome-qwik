# awesome-qwik

Qwik resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [qwik.dev/docs](https://qwik.dev/docs/)
- [qwik.dev/docs/routing](https://qwik.dev/docs/routing/)
- [QwikDev/qwik](https://github.com/QwikDev/qwik)
- [qwik.dev/playground](https://qwik.dev/playground/)

## Practical comparison

Render a large list and record scripts fetched before and after the first interaction.

Compare first-click delay and transferred bytes with an eagerly initialized list.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
