The purpose of this project is to develop the next generation of the BKR travel demand model in cooperation with the Cities of Bellevue, Kirkland, and Redmond.  The next generation BKR model will be a localized implementation of PSRC’s SoundCast  model, which uses DaySim  for demand modeling and EMME for supply modeling.

# Project Management

- [[Scope of Work]]
- [[Meeting Notes]]

# User's Guide
BKRCast is based on PSRC's (Puget Sound Regional Council) [SoundCast](https://github.com/psrc/soundcast) activity-based regional transportation model.  Both BKRCast and SoundCast use the same EMME-based network procedures, Daysim for resident demand, and supplemental demand models for externals, trucks, etc.  BKRCast is different from SoundCast in three primary ways:
    - BKRCast uses a BKR specific zone system and networks.  This zone system has more zones in the BKR region and less zones in the rest of the PSRC region
  - BKRCast has four time periods for networks (AM, MD, PM, NT) in order to reduce runtimes and data needs.
  - BKRCast has a population sampling procedure that oversamples households in the BKR region, while undersampling households outside the region, in order to increase model stability and decrease runtime
  - (Still To Do) BKRCast was locally calibrated/validated.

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
- [[Create a Scenario]]

# Utilities
This section provides additional procedures and tools that may be useful while working with BKRCast.

- [[SoundCast to BKRCast]]
- [Convert Markdown to MSWord](https://github.com/RSGInc/BKRCast/wiki/Markdown-to-MSWord )
- [[Troubleshooting]]