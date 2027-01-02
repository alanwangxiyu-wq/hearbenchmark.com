# iKHO Fabric HEAR

A pitch-oriented representation for mono audio at 48 kHz. This is a method and evaluation note for a partial HEAR submission. Model weights and training code are private.

## Representation

- Each four-second window produces a 1,216-dimensional scene vector. A fixed 704-dimensional front end combines harmonic peaks, onset cues and periodicity. Nine time steps of estimated pitch, confidence, relative energy and spectral brightness are passed to a six-layer transformer. Its 512-dimensional mean-pooled output is normalized and scaled by 0.8 before concatenation.
- The encoder shares attention across 58 feed-forward paths. One path is selected per window from the trajectory, using fixed thresholds. There are 800,263,680 learned encoder parameters across paths and 20,000,256 active per window. The full training model had 800,291,846 parameters including 28,166 in heads omitted during HEAR extraction. The spectral front end has no learned parameters.
- Shorter clips are zero-padded centrally. Longer clips use consecutive four-second windows with a final right-aligned window for any remainder. We average their scene vectors. Task identifiers, filenames and labels are excluded from the representation.
- The separate 96-dimensional timestamp representation uses log band energies from centered 100 ms Hann windows with a 50 ms hop. It has no fitted parameters and does not use the scene transformer.

## Training and data

The encoder learned from musical timing and expression data. Training included tap intervals from [GlobalTap](https://github.com/williambotticelli-wells/GlobalTap) by Botticelli-Wells et al., manual onset annotations from [Huw Cheston's Jazz Trio Database](https://github.com/HuwCheston/Jazz-Trio-Database), behavioral records and event times from [Zhou et al., OpenNeuro ds007471](https://doi.org/10.18112/openneuro.ds007471.v1.0.0), and loudness trajectories and preference comparisons from [Cancino-Chacón et al., The Con Espressione Game Dataset](https://doi.org/10.5281/zenodo.3968828). We trained the encoder and fixed the routing thresholds without HEAR examples. Each downstream classifier was fitted on its assigned training split. On cross-validation tasks, the kit selects hyperparameters on the first split and reuses them for the remaining folds.

## Evaluation protocol

We evaluated locally on Apple silicon with the [HEAR 2021.3 tasks at 48 kHz](https://doi.org/10.5281/zenodo.6332517) from Turian et al. Archive checksums were verified. For some tasks we retrieved archive data from record 5887964 and verified the completed archive against its corresponding 2021.3 checksum. The same frozen representation was used across tasks.

Our [HEAR API](https://hearbenchmark.com/hear-api.html) adapter uses PyTorch tensors with an MLX scene encoder. It passed [hear-validator](https://github.com/hearbenchmark/hear-validator/tree/8c2cb840f1b47631efd9eec91ea70fdb46045535) locally. We streamed audio into a custom extractor for this implementation. We used the published split files, label vocabulary and seeded packing order, and checked the resulting layout against the kit. We used the [HEAR-Eval-Kit prediction runner](https://github.com/hearbenchmark/hear-eval-kit/tree/855964977238e89dfc76394aa11c37010edb6f20) with the default eight-point search, validation selection and deterministic CPU execution. The local environment used Python 3.12, PyTorch 2.5.1 and Lightning 1.9.5. For scene tasks we omitted unused event-only imports and scorers when loading the score module. The applicable scores, grid and prediction logic were unchanged.

For DCASE 2016 the eight grid trials completed, but the kit's test step looked up the stopping epoch (320) in place of the validation-selected checkpoint (119) under our Lightning version. We restored the selected checkpoint, set Lightning's completed epoch to 119 and reran validation. This reproduced F1 of 0.5721040368 and the selected 250 ms median filter and 125 ms minimum duration. We then ran the kit's test function and separately recomputed onset F1 from the predicted events. This score comes from the resumed test step. The event branch is independent of the scene encoder.

The front end was designed for pitch and developed with knowledge of earlier NSynth results. The two NSynth protocols share 500 test filenames. All shared examples stay in their corresponding split. These results are not independent blind replications. On the 3,560 remaining 50h test filenames the full model classified 3,277 correctly. Only the official full-split metrics are submitted. On 50h a spectral-only control reached 91.82%, so the score reflects substantial contributions from signal processing. Isolated-note classification does not establish music preference prediction or live ensemble quality.

We extended this evaluation with Speech Commands full, Vocal Imitation and VoxLingua107 top 10 using the same frozen encoder, adapter, split definitions and prediction runner. For Vocal Imitation we used only the human imitations. Reference identifiers specify the classes. For VoxLingua107 we used the released speech excerpts. The published folds can share source video identifiers, so this score does not estimate transfer to entirely new sources. We released optimizer buffers after completed fits and discarded model objects for unselected grid points to reduce peak memory. We repeated the Vocal Imitation and VoxLingua107 runs and checked their fold scores from held predictions. We also recomputed Speech Commands full accuracy from the test predictions. The full and 5h variants share all 4,890 test filenames and labels. We extracted features separately from each archive. Only results from this encoder appear here.

## Local primary scores

The table includes every completed task. Scores use the kit's test output or its unweighted mean over test folds. No overall score is computed.

| HEAR task | Metric and evaluation size | Score |
| --- | --- | ---: |
| NSynth Pitch 50h | Accuracy, 3740 / 4060 | 0.921182275 |
| NSynth Pitch 5h | Accuracy, 458 / 500 | 0.916000009 |
| Beijing Opera | Mean accuracy, 5 folds | 0.970301425 |
| Gunshot | Mean accuracy, 7 folds | 0.907738090 |
| Speech commands 5h | Accuracy, 1599 / 4890 | 0.326993853 |
| CREMA-D | Mean accuracy, 5 folds | 0.466658443 |
| Libricount | Mean accuracy, 5 folds | 0.387412584 |
| DCASE 2016 | Onset F1 (200 ms), 14 test clips | 0.546987951 |
| Speech commands full | Accuracy, 1938 / 4890 | 0.396319032 |
| Vocal Imitation | Mean mAP, 3 folds, 5,601 examples | 0.041239458 |
| VoxLingua107 top 10 | Mean accuracy, 5 folds, 972 examples | 0.157393603 |

## Evaluation data credits

We used the [HEAR task releases and accompanying notices](https://zenodo.org/api/records/6332517/files/LICENSE.txt/content) to compute features, train evaluation heads and report aggregate metrics. Audio and per-record data are excluded from this note. No endorsement is implied.

* [NSynth](https://magenta.withgoogle.com/datasets/nsynth) by Jesse Engel, Cinjon Resnick, Adam Roberts, Sander Dieleman, Mohammad Norouzi, Douglas Eck and Karen Simonyan, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
* [Beijing Opera Percussion Instrument Dataset](https://doi.org/10.5281/zenodo.1285212) by Mi Tian, Ajay Srinivasamurthy, Mark Sandler and Xavier Serra, CC BY 4.0.
* [Gunshots recorded in an open field](https://doi.org/10.5281/zenodo.3997406) by Seth Cooper and Steven Shaw, [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
* [Speech Commands](https://www.tensorflow.org/datasets/catalog/speech_commands) by Pete Warden and contributors, CC BY 4.0.
* [LibriCount](https://doi.org/10.5281/zenodo.1216072) by Fabian-Robert Stöter, Soumitro Chakrabarty, Emanuël Habets and Bernd Edler, CC BY 4.0.
* Contains information from [CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D) by Cao et al., made available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/) and [Database Contents License 1.0](https://opendatacommons.org/licenses/dbcl/1-0/).
* [DCASE 2016 Task 2](https://dcase.community/challenge2016/task-sound-event-detection-in-synthetic-audio) by the task organizers. The [development](https://archive.org/details/dcase2016_task2_train_dev) and [test](https://archive.org/details/dcase2016_task2_test_public) archives are listed under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) and CC BY 4.0 in the HEAR notices.
* [Vocal Imitation Set v1.1.3](https://doi.org/10.5281/zenodo.1340763) by Bongjun Kim and Bryan Pardo, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
* [VoxLingua107](https://arxiv.org/abs/2011.12998) by Jörgen Valk and Tanel Alumäe, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) for the HEAR speech task.
