The purpose of this project is to develop the next generation of the BKR travel demand model (BKRCast) in cooperation with the cities of Bellevue, Kirkland, and Redmond. The BKRCast model will be a localized implementation of the Puget Sound Regional Council (PSRC) SoundCast activity-based (AB) model, which uses DaySim for demand modeling and EMME for supply modeling.

# User's Guide
The BKRCast model is based on PSRC's [SoundCast](https://github.com/psrc/soundcast) AB regional transportation model.  Both BKRCast and SoundCast use EMME for network procedures, DaySim for resident demand, and supplemental demand models for externals and trucks, among others. The BKRCast model differs from the SoundCast model in three ways:
  - BKRCast uses a BKR-specific zone system and networks; this zone system has more zones in the BKR region and fewer zones in the PSRC region
  - BKRCast has four time periods (AM, MD, PM, NT) for networks to reduce run times and data needs
  - BKRCast has a population sampling procedure that oversamples households in the BKR region and undersamples households outside the region to increase model stability and decrease run time
  - BKRCast is being locally calibrated/validated

## Sections

- [[Overview]]
- [[System Requirements]]
- [Setup](BKRCast-Setup)
- [[Run Model]]
- [[Model Run Settings]]
- Model System
  - [[Model Design]]
  - [[Activity-Based Model]]
  - [[Other Demand Models]]
  - [[Network Models]]
- Model Directory
  - [[Master Directory]]
  - [[Scripts]]
  - [[Inputs]]
  - [[Outputs]]
- [[Calibration]]
- [[Create a Scenario]]

# Utilities
This section provides additional procedures and tools that may be useful while working with BKRCast:

- [[SoundCast to BKRCast]]
- [[Calibration Summaries | calibration-summaries]]
- [Convert Markdown to MSWord](https://github.com/RSGInc/BKRCast/wiki/Markdown-to-MSWord )
- [[Troubleshooting]]

# Project Management

- [[Scope of Work]]
- [[Meeting Notes]]