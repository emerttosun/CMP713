# Customer Data: Data Dictionary

**Story.** A mobile operator in Turkey is losing customers. `customers.csv` is a snapshot of 8,000 customers taken some time ago, together with whether each of them left the company in the month after the snapshot (`churned`). `customers_new.csv` is a snapshot of 4,000 customers taken today, in the same format but without `churned`: nobody knows yet who of them will leave in the coming month. Every usage column refers to the last month before the snapshot.

| Column | Unit | Meaning |
|---|---|---|
| `customer_id` | | customer number |
| `city` | | city of the line's registered address |
| `age` | years | age of the person who registered the line |
| `gender` | | gender of the person who registered the line |
| `tenure_months` | months | time since the line was opened |
| `contract_months_left` | months | time left until the current contract ends |
| `monthly_bill_TL` | TL | the last monthly bill |
| `extra_charges_TL` | TL | charges on the last bill beyond the tariff |
| `call_seconds` | s | talk time |
| `dropped_call_pct` | % | share of the line's calls dropped by the network |
| `data_MB` | MB | mobile data used |
| `social_MB` | MB | mobile data used by social media apps |
| `video_MB` | MB | mobile data used by video apps |
| `gaming_hours` | hours | time spent in online games |
| `ping_ms` | ms | average latency to game servers |
| `throttle_days` | days | days on which the line's speed was reduced because the data allowance was used up |
| `phone_brand` | | brand of the phone in use |
| `phone_value_TL` | TL | estimated market value of the phone |
| `cpu_score` | | benchmark score of the phone's processor (higher is faster) |
| `complaints` | | complaints to the call centre in the last 3 months |
| `survey_score` | 1-10 | answer to "Would you recommend us to a friend?" |
| `churned` | yes/no | `yes` if the customer left in the month after the snapshot (only in `customers.csv`) |
