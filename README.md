# CPF and CNPJ validator (Brazil) (runs in your browser)

Validate a Brazilian CPF (people) or CNPJ (companies) before you ask an identity service about it.

## Install and run

Open `index.html` through any static server. ES modules do not load from `file://`, so from the repository folder:

```bash
cd cpf-cnpj-validator-online
python -m http.server 8000
# then open http://localhost:8000
```

Everything runs in the browser and nothing is uploaded. To host it, publish the repo with GitHub Pages (Settings, Pages, deploy from the main branch).

## Usage

The logic lives in `src/core.js` and has no DOM dependency, so you can import it into your own page or bundler too:

```js
import { validateCpf } from "./src/core.js";

const result = validateCpf("529.982.247-25");
console.log(result);
```

## What it does

- Removes the dots, dashes and slashes and checks for 11 digits (CPF) or 14 (CNPJ).
- Rejects numbers made of one repeated digit, which satisfy the formula but are not issued.
- CPF: weights 10 down to 2 for the first digit and 11 down to 2 for the second. CNPJ: the 5-4-3-2-9-8-7-6-5-4-3-2 and 6-5-4-3-2-9-8-7-6-5-4-3-2 weights. A remainder under 2 gives 0.
- Formats the result as 000.000.000-00 or 00.000.000/0000-00.

## What it does not do

- It checks structure only. Whether the number is active, or belongs to the person in front of you, is a question for the Receita Federal service or an ID check.
- The new alphanumeric CNPJ format that is being phased in is not handled.

## Development

There are no test dependencies. Run `node --test`; the cases are data in `test/cases.json`, so adding one is a few lines of JSON.

## Related tools

After the number is accepted, FaceOnLive's SDKs handle the identity step: reading the document, matching the face and checking liveness.

[FaceOnLive](https://faceonlive.com) · [GitHub](https://github.com/FaceOnLive)

## License

MIT, see [LICENSE](LICENSE).
