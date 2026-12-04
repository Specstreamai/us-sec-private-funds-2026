[![SpecStream DA](https://api.specstream.ai/v1/badge/authority?domain=specstream.ai)](https://specstream.ai/tools/backlink-checker)

# US SEC private funds, 2026

SpecStream, the live web data engine.

The 10,000 largest private funds that SEC registered and exempt reporting advisers list in Form ADV Schedule D, ranked by gross asset value, with the SEC private fund ID, fund type, adviser and its firm CRD number, adviser city and state, gross assets, beneficial owners, minimum investment, share owned by non US persons, fund of funds flag, domicile, and the auditor, administrator, custodians, prime brokers and marketers each fund names. Together they hold $29.73 trillion. Fund administrators, auditors, prime brokers, fund lawyers, placement agents and allocators use it to see every large fund and who services it.

## In numbers

| | |
|---|---|
| Funds | 10,000 |
| Gross asset value | $29.73 trillion |
| Median fund | $1.2B (smallest $609M) |
| Advisers | 2,506 |
| Beneficial owners | 13,935,976 |
| Form ADV filed | 2025-03-18 to 2026-10-30 |

## What the data shows

* Hedge funds: 3,048 funds with $16.01 trillion, 53.8% of the assets. Private equity: 4,263 funds with $8.49 trillion. Venture capital: 742 funds with $1.14 trillion. Real estate: 562 funds with $1.03 trillion.
* The top 10 advisers manage 17.6% of the assets here: Citadel Advisors LLC $1.09 trillion; Millennium Management LLC $712.0B; Qube Research & Technologies Limited $579.5B; Capula Investment Management LLP $568.9B; Kohlberg Kravis Roberts & Co. L.P. $454.6B.
* 49.0% of the funds are organized in Delaware, 28.5% in the Cayman Islands and 8.7% in Luxembourg.
* 83.7% are audited by a Big Four firm.
* 19.6% name a prime broker; the most named are Goldman Sachs & Co. LLC 718; J.P. Morgan Securities LLC 617; Morgan Stanley & Co. LLC 604.
* The most named administrators are Gen II Fund Services, LLC 346; SEI Global Services, Inc. 308; SS&C Technologies, Inc. 307.
* The median minimum investment is $5M, and non US persons own 42% of a fund on average.

## Columns

| Column | What it holds |
|---|---|
| fund, sec_private_fund_id | Fund name and SEC private fund ID (805 number) |
| fund_type | Hedge, private equity, venture capital, real estate, liquidity, securitized asset or other |
| adviser, adviser_firm_crd | Adviser firm and its firm CRD number |
| adviser_city, adviser_state | Adviser's main office |
| gross_asset_value_usd | Gross asset value in US dollars |
| beneficial_owners, minimum_investment_usd, pct_owned_non_us | Investors, minimum investment and percent owned by non US persons |
| fund_of_funds, organized_in | Fund of funds flag and domicile |
| auditor, administrator, custodians, prime_brokers, marketers | Service providers named in Schedule D |
| form_adv_filed, source | Filing date and the adviser's Form ADV on the SEC site |

## Live lookup, full list and API

* Free lookup of any SEC registered or exempt reporting adviser: https://specstream.ai/tools/ria-advisor-lookup
* All 126,391 private funds by type, domicile, adviser and service provider: https://specstream.ai/data/private-funds
* Monthly Pro Pass: $49 a month for 5,000 rows a month across every ready list, plus $49 of API credit: https://specstream.ai/data/private-funds
* The same rows by API: `GET https://api.specstream.ai/v1/data/lists/rows`. New accounts get $2 of credit, no card: https://specstream.ai/signup

## Sources and license

SEC Form ADV Part 1A Schedule D, Section 7.B.(1), a US government work. Every person's name, email and phone is left out; funds, advisers and service providers are firms only. This sample is released under CC BY 4.0: credit SpecStream (https://specstream.ai).

Also on Hugging Face: https://huggingface.co/datasets/SpecStreamAI/us-sec-private-funds-2026 and Kaggle: https://www.kaggle.com/datasets/specstream/us-sec-private-funds-2026

## Related data and plans

* Investors and private funds: [VC and PE investor data](https://specstream.ai/vc-pe-investor-data)
* Open samples with DOIs: [private fund managers from SEC Form ADV](https://zenodo.org/records/24814044) and [SEC Form C crowdfunding companies](https://zenodo.org/records/24814059)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
