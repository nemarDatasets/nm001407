# Causal relationship between the right auditory cortex and speech-evoked envelope-following response: tDCS-EEG dataset

BIDS conversion of the BioSemi BDF tDCS-EEG recordings from GIN (`https://gin.g-node.org/guangting-mai/tdcs-eeg_data_cercor-bhab298`, commit `a1d41b098596a251e8ee4a8c6782e3c38aa67444`, `CC0-1.0`).

Companion publication: Mai & Howell, *Cerebral Cortex* (2021), `https://doi.org/10.1093/cercor/bhab298`.

## Scope
- 5 participant folders (`01..05`), 110 BrainVision recordings converted from BDF (`pre-tDCS` / `post-tDCS`, left/right ear blocks).
- Auxiliary `.mat`/summary `.txt` files omitted.

## Ethics
The present study was approved by the UCL Research Ethics Committee, and informed consents were obtained from all participants who were recruited for the experiments. (Companion publication: `https://doi.org/10.1093/cercor/bhab298`.)


## File Organization & Recording Setup
- **Format:** 110 BrainVision recordings converted from BDF (`.vhdr`, `.vmrk`, `.eeg`), organized in BIDS format under `sub-<label>/eeg/`.
- **Channel Count:** 48 channels per recording
- **Sampling Rate:** 16384.0 Hz

Upstream license file: https://gin.g-node.org/guangting-mai/tdcs-eeg_data_cercor-bhab298/raw/master/LICENSE
