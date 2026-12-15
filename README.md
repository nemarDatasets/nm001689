[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001689-blue)](https://doi.org/10.82901/nemar.nm001689)

# 5-Class Burst C-VEP with Dry EEG

Raw (unprocessed) 8-channel dry-electrode scalp EEG from 24 healthy volunteers during a five-target burst code-modulated visual evoked potential (c-VEP) task, converted to BIDS (BrainVision) from the Zenodo record "5-Class Burst C-VEP with Dry EEG" (Cabrera Castillos and Dehais, record 10.5281/zenodo.13838406, published 2024-09-25, CC-BY-4.0).

## Source and licence
- Source: https://doi.org/10.5281/zenodo.13838406 (this exact record; the record's concept DOI is not used). Licence CC-BY-4.0, matching the LICENSE file and `License` field.
- Upstream states that no preprocessing, slicing or epoching was applied; the EEG was recorded with an 8-electrode dry Enobio system at 500 Hz and streamed with Lab Streaming Layer. Sampling rate in the converted files: 500 Hz (unchanged).
- Upstream notes that the Enobio streaming system introduced a constant 80 ms lag that is NOT corrected in the data (and not corrected here); event times are as stored upstream.

## What was converted
- All 72 upstream EEGLAB recordings (.set/.fdt): participants P1 to P24 in each of the three upstream folders `Dry_Full`, `Dry_Gabor` and `Dry_Ricker`. Nothing from the archive was omitted except the archive itself; the upstream `.loc` file was used for electrode names.
- Participant P<N> is `sub-<NN>` (P1 is `sub-01`). 24 participants, matching the upstream description.
- Task labels are the upstream folder names: `task-full` (Dry_Full), `task-gabor` (Dry_Gabor), `task-ricker` (Dry_Ricker). The upstream description lists three stimulus conditions (Gabor-based textures, Ricker-based textures, plain stimuli); it does not state which folder is the plain condition, so `full` is not assigned a stimulus description here.
- Total recording time measured from the converted headers: about 5.64 h across 72 recordings.

## Channels and units
- 8 EEG channels per recording. Upstream names them with the generic Enobio scheme and provides a `.loc` file mapping them in order to PO7, O1, Oz, O2, PO8, PO3, POz, PO4; this mapping was applied.
- The physical unit of the stored values is not documented upstream; `units` in `*_channels.tsv` is `n/a`. Reference, ground and mains frequency are not documented upstream (`n/a`).

## Events
- `events.tsv` markers are the upstream EEGLAB event labels. `BURST_1` to `BURST_5` are marker names; long strings of 0 and 1 followed by `_<k>` are also stored upstream as event types. Their meaning is not documented beyond the names, so they are kept unchanged.

## Ethics
The upstream record states: "The study was approved by the ethics committee of the University of Toulouse (CER approval number 2023-749) and was carried in accordance with the declaration of Helsinki." (quoted in `EthicsApprovals`).
