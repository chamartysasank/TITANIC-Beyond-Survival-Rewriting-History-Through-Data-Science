# TITANIC — Beyond Survival

> Understanding history. Learning from data. Designing safer futures.

A data science investigation that moves beyond passenger survival classification to explore alternative evacuation and flotation scenarios.

## Research question
Could improved resource allocation and emergency preparedness have changed the outcome of the Titanic disaster?

## Results at a glance

| Metric | Result |
|---|---:|
| Labeled passenger records | 891 |
| Dummy classifier accuracy | 62.69% |
| Random Forest holdout accuracy | 80.22% |
| Unlabeled test predictions | 418 |
| Lifeboat records | 18 |
| Unused places (positive gaps) | 264 |
| Early-priority additional occupants (scenario) | 185 |
| Hypothetical additional flotation places | 220 |
| Combined additional survivors (scenario) | 293 |

## Methodology
1. Exploratory analysis of class, gender, age, fare, family size and embarkation; heatmap, interactive 3D and Sankey visualizations.
2. Feature engineering, dummy baseline and Random Forest classification using a 70/30 split (random state 0).
3. Lifeboat utilization, launch timeline and phase-wise capacity analysis. Time–utilization Pearson correlation: +0.522.
4. Hypothetical evacuation recovery scenarios, including early-priority recovery rates of 80%, 60% and 40%.
5. Alternative flotation and Archimedes' principle: a hypothetical 3 × 2 × 0.1 m wooden platform has 315 kg theoretical additional load at full submersion, reduced to 192 kg with an assumed 20% reserve (two 70 kg people).
6. Combined intervention scenario using assumed accessibility and survival rates.

## Combined scenario

| Intervention | Places | Accessibility | Survival | Integer estimate |
|---|---:|---:|---:|---:|
| Improved evacuation | 185 | 100% | 95% | 175 |
| Emergency rafts | 150 | 80% | 85% | 102 |
| Wooden platforms | 40 | 60% | 50% | 12 |
| Floating objects | 30 | 50% | 30% | 4 |
| Total | 405 | — | — | 293 |

Using the notebook's British inquiry baseline of 2,201 aboard and 711 survivors, the illustrative scenario yields 1,004 survivors (32.30% to 45.62%, +13.31 percentage points).

## Visual results

### Eda
![eda](assets/eda.png)

### Evacuation Timeline
![evacuation-timeline](assets/evacuation-timeline.png)

### Feature Importance
![feature-importance](assets/feature-importance.png)

### Final Outcome
![final-outcome](assets/final-outcome.png)

### Lifeboat Capacity
![lifeboat-capacity](assets/lifeboat-capacity.png)

## Run locally

Download `train.csv` and `test.csv` from the [Kaggle Titanic competition](https://www.kaggle.com/competitions/titanic/data) and place them beside the notebook. The lifeboat CSV is loaded from the internet.

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `Titanic_Beyond_Survival.ipynb` and run cells in order. The repository includes saved outputs; a full fresh execution has not been verified.

## Data and limitations
- Passenger data: Kaggle Titanic competition. The 418 test predictions (149 positive, 269 negative) have no supplied ground truth; they are not a measured test accuracy.
- Lifeboat data: [vcd Lifeboats via Rdatasets](https://vincentarelbundock.github.io/Rdatasets/csv/vcd/Lifeboats.csv). The 18 records are incomplete; positive unused gaps are not net spare capacity, and side labels and launch records require historical verification.
- Historical baseline: British Wreck Commissioner's Inquiry (1912), as adopted in the notebook; historical counts vary.
- Scenario probabilities, extra resources and reserve buoyancy are assumptions, not validated historical or engineering estimates. The combined model assumes distinct passengers and deployable resources. It does not prove that 293 lives could have been saved.
- Ship stability, flooding, structural strength, cold exposure and rescue dynamics remain future research.
- Notebook feature importances are model importance scores, not survival probabilities or causal effects.

## Author
CH. Sasank — B.Tech Computer Science & Engineering
