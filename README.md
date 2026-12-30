# Logistics Operations Analytics

Which shipments arrive late, what makes them late, and which carriers are worth their price? This project works through those questions on 60,000 simulated shipments.

## What it found

- **About 81% of shipments arrived on time.** The late ones were 1.2 days late on average.
- **Distance matters most.** 28% of shipments going 1,001 to 2,000 miles were late, against 11% of those going 1,000 miles or less.
- **Carriers differ on price, not punctuality.** Their on-time rates sit within two points of each other (79.7% to 81.5%), while cost per mile runs from $2.19 to $4.31.
- **Late shipments can be flagged before they leave, but only roughly.** On 15,000 shipments it hadn't seen, the model caught 67% of the late ones. Two out of three warnings were false alarms (ROC AUC 0.72).

![Share of shipments that arrived late, by distance](reports/figures/late_rate_by_distance_bucket.png)

These patterns come from rules built into the simulation. They show that the analysis can find them, not how real carriers perform.

## Run it

```bash
git clone https://github.com/Mishra95Saket/logistics-ops-analytics.git
cd logistics-ops-analytics
pip install -r requirements.txt
python run_pipeline.py --seed 42
```

If you use Conda, run `conda env create -f environment.yml` and `conda activate logistics-ops` in place of the `pip` line. The seed is fixed, so you'll get the same results.

## What it does

| Step | File |
| --- | --- |
| Creates shipments, carriers, lanes, hubs and weather events | `src/generate_data.py` |
| Checks the raw tables before using them | `src/validate_data.py` |
| Joins them and builds the features | `src/etl.py` |
| Works out on-time and cost figures, with charts | `src/analysis_kpis.py` |
| Ranks lanes and carriers and looks for causes of delay | `src/analysis_business_questions.py` |
| Fits and tests the late-shipment model | `src/model_delay_risk.py` |

Tables are saved to `reports/tables` and charts to `reports/figures`.

## Next steps

- Split delays into pickup, long-haul and last-mile
- Add the cost of missed delivery commitments
- Forecast shipment volume
- Test what happens when volume moves from one carrier to another
