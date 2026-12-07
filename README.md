# Illinois Serious OSHA Safety Citations CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US OSHA Workplace Safety Inspection v2 Directory** (177,584 total rows across US OSHA workplace safety inspection and citation lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Illinois Serious OSHA Safety Citations"
```

## Sample Schema

Columns: `establishment`, `city`, `state_name`, `naics_code`, `industry_label`, `ownership`, `employees`, `inspection_number`, `opened_date`, `insp_type_label`, `focus_label`, `violations`, `serious_violations`, `penalty_display`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-osha-safety-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
