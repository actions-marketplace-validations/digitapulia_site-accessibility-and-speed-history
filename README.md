# Site accessibility and speed history

Measure the accessibility and speed of your pages after each deploy, keep the history, and stop the build when they get worse.

After your site is online, the action tells [digitapulia.tech](https://digitapulia.tech/en/products/site-accessibility-and-speed-history/)
that you have deployed it. digitapulia.tech measures the pages you chose: their accessibility, with axe-core against WCAG levels A and
AA, and their speed. It compares each page with its own earlier measures — accessibility with the measure before, the times with the
median of the last three — and keeps the series in your account, with a dated report for each deploy.

The action waits for the measures, writes the report in the job summary, and stops the build if a page has got worse.

## Usage

Add the step after the one that deploys your site:

```yaml
- uses: digitapulia/site-accessibility-and-speed-history@v1.0.0
  with:
    api-key: ${{ secrets.DIGITAPULIA_TECH_API_KEY }}
    site: https://www.example.com
```

For the strongest guarantee, pin the action to the full commit of the release instead of its tag.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `api-key` | empty | Your digitapulia.tech API key, stored as a secret. When it is empty, nothing is measured: the step writes a notice and succeeds. |
| `site` | — | The address of the site you have just deployed. It must be one of the sites your business follows on digitapulia.tech. |
| `name` | the commit | A name for this deploy, up to 100 characters, shown in your account and in the report. |
| `wait` | `true` | Wait up to 10 minutes for the measures. With `false`, the step only announces the deploy and the measures arrive in your account. |
| `fail-on-worse` | `true` | Stop the build when a page has got worse than before. With `false`, the pages that got worse are shown as warnings. |

If the measures are not finished after 10 minutes, the step ends without stopping the build, and the report is in your account.

## Outputs

| Output | What it holds |
|---|---|
| `id` | The identifier of this deploy at digitapulia.tech. |
| `state` | `finita` when the measures are done; otherwise the state they were in when the step ended. |
| `worse` | `true` when a page has got worse than before. |
| `report` | The address of the dated report in your account. |

## What you need

- A package of [Site accessibility and speed history](https://digitapulia.tech/en/products/site-accessibility-and-speed-history/),
  bought on digitapulia.tech, with the site among the ones your business follows, and an API key created in your account there.
  It is sold to businesses with a VAT number in the European Union. You can measure a page for free on the product's page first.
- bash, `curl` and `jq` on the runner — GitHub-hosted runners have all three.

Measure the site that is online, not a preview: a preview address is not one of the sites you follow.

Pull requests from forks do not receive your secrets: on those nothing is measured, and the build is not stopped.

## What the step sends to digitapulia.tech

- The address of the site and the name of the deploy.
- Your API key, in the `Authorization` header.
- A `User-Agent` that names this action and its version. digitapulia.tech counts, per day, how many calls come from each version of
  the action, without IP addresses or the content of the calls.

It sends nothing else: no code, no file of your repository, not the repository's name. digitapulia.tech then opens the pages of
your site, as a visitor would. How it handles data is in its [privacy notice](https://digitapulia.tech/en/privacy/).

## Licence and terms

The code of this action is released under the [MIT licence](LICENSE). The service it calls is provided under the
[terms of use of digitapulia.tech](https://digitapulia.tech/en/terms/), which are this action's end-user licence agreement.

## Support

Write to info@digitapulia.tech. To report a vulnerability, follow the [security policy](SECURITY.md).

## The product's page

[English](https://digitapulia.tech/en/products/site-accessibility-and-speed-history/) ·
[Italiano](https://digitapulia.tech/it/prodotti/storico-accessibilita-e-velocita-sito/) ·
[Español](https://digitapulia.tech/es/productos/historial-de-accesibilidad-y-velocidad/)
