# Awesome Nowcasting

A curated list of datasets, papers, and author-released code for **radar-based precipitation nowcasting**. The focus is on forecasts at 0–3 h, with selected longer-lead studies that connect radar nowcasting to multimodal short-range forecasting.

- [Datasets](#datasets)
- [Models](#models)

## Datasets

Every entry contains weather-radar observations or a radar-derived product. For multimodal tasks, the descriptions identify how the radar data are used.

### Forecasting and verification datasets

| Resource | Region and type | Radar target or product | Access |
| --- | --- | --- | --- |
| HKO-7 | Hong Kong radar benchmark | Single-height CAPPI sequences with online and offline protocols. | [Benchmark, paper, and data instructions](https://github.com/sxjscience/HKO-7) |
| CIKM AnalytiCup 2017 | Shenzhen, China, challenge dataset | Multilevel Doppler weather-radar echoes for forecasting gauge-observed rainfall. | [Competition and data access](https://tianchi.aliyun.com/competition/entrance/231596/introduction) |
| SEVIR | United States storm-event benchmark | Radar-derived VIL alongside satellite and lightning observations. | [Data](https://registry.opendata.aws/sevir/) · [Benchmark code](https://github.com/MIT-AI-Accelerator/neurips-2020-sevir) |
| MeteoNet | Two regional domains in France | Radar reflectivity and rainfall products alongside stations, satellites, and weather models. | [Data and documentation](https://github.com/meteofrance/meteonet) |
| TAASRAD19 | Trentino and surroundings, Italian Alps | Five-minute, 500 m maximum-reflectivity composites with curated precipitation sequences. | [Paper](https://doi.org/10.1038/s41597-020-0574-8) · [HDF5](https://doi.org/10.5281/zenodo.3865889) · [NetCDF](https://doi.org/10.5281/zenodo.3866204) |
| NJU-CPOL | China polarimetric radar event data | C-band radar observations for studying convective evolution and polarimetric nowcasting. | [Released data used by FURENet](https://zenodo.org/records/5109403) |
| c4dl-multi | Switzerland, multisource thunderstorm dataset | Preprocessed 1 km, 5-minute radar and complementary observations. Heavy precipitation is evaluated as a 60-minute accumulation. | [Data](https://zenodo.org/records/6802292) · [Paper](https://doi.org/10.1029/2022GL101626) |
| LDCast benchmark data | Switzerland and Germany, radar rainfall forecasting | Preprocessed 1 km, five-minute Swiss radar precipitation sequences and a German radar test domain for cross-region evaluation. | [Data and trained weights](https://zenodo.org/records/7780914) · [Protocol](https://arxiv.org/abs/2304.12891) |
| Weather4cast | Europe, satellite-to-precipitation challenges | Satellite inputs with weather-radar rainfall as the forecast reference. Tasks and accumulation windows vary by edition. | [2023 data](https://weather4cast.net/neurips2023/get-the-data/) · [2025 tasks](https://weather4cast.net/neurips2025/challenge/) |
| 3D-NEXRAD (STC-GS) | United States, processed 2020–2022 storm-event subset | Five-minute multilevel radar volumes derived from GridRad-Severe, with full and mini subsets. | [Data](https://huggingface.co/datasets/Ziyeeee/3D-NEXRAD) · [Protocol and loaders](https://github.com/Ziyeeee/STC-GS) |
| Malý Javorník radar | Slovakia, selected 2016–2019 observations | Five-minute weather-radar observations used to prepare gridded precipitation sequences for LUPIN. | [Dataset](https://doi.org/10.17632/whwgrycztz.1) · [Processing and model code](https://github.com/kinit-sk/LUPIN) |
| UK Nimrod sampled benchmark | United Kingdom, 1,000 ready-to-use sequences | Sampled 5 km, 15-minute radar-derived rainfall sequences from the Met Office archive. | [Data and sampling code](https://doi.org/10.5281/zenodo.17713618) · [Paper](https://arxiv.org/abs/2512.17924) |
| RQA-70K (RadarQA) | United States, forecast verification benchmark | Colorized SEVIR VIL reference sequences paired with forecast outputs and annotated quality judgments. | [Release](https://github.com/hexmSeeU/RadarQA) · [NeurIPS 2025 paper](https://proceedings.neurips.cc/paper_files/paper/2025/hash/beb667eee2fecb594dc3154950ef7aa4-Abstract-Conference.html) |
| StormBench | United States and France multimodal benchmark | Region-specific radar products paired with satellite, station, and reanalysis fields. | [Download](https://huggingface.co/datasets/Wow28/StormInsight) · [Protocol](https://proceedings.mlr.press/v306/chen26aa.html) |
| CIDS | Southeastern China convective-initiation dataset | Radar-derived convective-cell labels and collocated satellite features. | [Paper](https://doi.org/10.1038/s41597-026-06902-3) · [Data](https://doi.org/10.57760/sciencedb.30286) |
| LangPrecip-160K | Radar–text sequence benchmark | Radar sequences paired with natural-language descriptions of storm motion for conditioned forecasting. | [Dataset release](https://github.com/UESTC-LXD/LangPrecip) · [ICML 2026 paper](https://proceedings.mlr.press/v306/ling26a.html) |
| Nowcast3D case samples | China, demonstration data | Input three-dimensional reflectivity volumes and verifying volumes. The release covers examples from the paper. | [Examples and instructions](https://github.com/Huaguan-Chen/Nowcast3D) |
| North China Multimodal Nowcasting Dataset | North China, May–August 2023 | Six-minute, 1 km S-band radar-derived rainfall with GNSS, surface observations, and ERA5 inputs. | [Data and documentation](https://github.com/Tanhhhhtjy/north-china-multimodal-nowcasting-dataset) |

### Radar archives and operational data services

| Resource | Region and type | Radar target or product | Access |
| --- | --- | --- | --- |
| NOAA NEXRAD Level II | United States volume-scan archive | Reflectivity, radial velocity, spectrum width, and dual-polarization moments where available. | [NCEI overview](https://www.ncei.noaa.gov/products/radar/next-generation-weather-radar) · [Cloud archive](https://registry.opendata.aws/noaa-nexrad/) |
| NOAA MRMS | Multi-radar/multi-sensor product suite | Gridded radar mosaics and radar-based or gauge-adjusted precipitation products. | [Product documentation](https://www.nssl.noaa.gov/projects/mrms/) · [Data access](https://mrms.nssl.noaa.gov/) |
| GridRad-Severe | United States, 3D severe-storm event archive | Five-minute gridded radar volumes and storm tracks. Available polarimetric moments depend on year. | [NSF NCAR data catalog](https://gdex.ucar.edu/datasets/d841006/) |
| RADKLIM | Germany reprocessed radar archive | Five-minute and hourly radar-derived precipitation products. | [DWD landing page](https://opendatat.dwd.de/climate_environment/CDC/help/landing_pages/doi_landingpage_RADKLIM_RW_V2017.002-en.html) |
| KNMI gauge-adjusted radar rainfall | Netherlands, climate archive | Five-minute, 1 km precipitation accumulations calibrated with gauges and released after climate processing. | [KNMI data platform](https://dataplatform.knmi.nl/dataset/rad-nl25-rac-mfbs-em-5min-netcdf4-2-0) |
| Met Office Nimrod | United Kingdom, radar archive | Gridded five-minute, 1 km rain-rate composites. | [CEDA catalog, registration required](https://catalogue.ceda.ac.uk/uuid/27dd6ffba67f667a18c62de5c3456350/) |
| FMI Weather Radar | Finland, national radar network | Radar reflectivity and rain-rate composites, individual radar moments, and ODIM HDF5 volumes. | [FMI cloud data](https://registry.opendata.aws/fmi-radar/) |
| EUMETNET Open Radar Data | Europe, national radar data services | Weather-radar volumes and products discoverable through the Open Radar Data API. | [Discovery and access documentation](https://eumetnet.github.io/openradardata-documentation/2-ORD-API-discovering-and-accessing-data/) |
| MeteoSwiss radar open data | Switzerland, operational radar products | Precipitation and reflectivity products, with polar volume data served through a short rolling cache. | [Product documentation](https://opendatadocs.meteoswiss.ch/d-radar-data) · [3D access](https://opendatadocs.meteoswiss.ch/d-radar-data/d5-polar-3d-radar-products) |

Radar measurements, radar-derived surface rainfall, and gauge-adjusted products define different targets. For cross-paper comparisons, record the target and units, spatial support, sampling and split, cadence, and lead times. For additional predictors, record the input availability at forecast issue time.

## Models

Each model is listed once under its main contribution, following the survey taxonomy. The resource column identifies author-released code, notebooks, data, partial implementations, or project pages. A dash marks an author resource that has yet to be verified. Preprints are labeled explicitly.

- [Classical baselines](#classical-baselines)
- [Implicit sequences](#implicit-spatiotemporal-sequence-models)
- [Explicit evolution](#explicit-motion-intensity-and-storm-structure-evolution)
- [Probabilistic and generative](#probabilistic-and-generative-models)
- [Physical priors and conditioning](#physical-priors-microphysics-and-environmental-conditioning)
- [Pretrained and generalist](#pretrained-and-generalist-foundation-models)

### Classical baselines

#### Lagrangian advection

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [STEPS](https://doi.org/10.1256/qj.04.100) | QJRMS 2006 | Probabilistic radar extrapolation with scale-dependent stochastic perturbations and NWP blending. | [pySTEPS implementation](https://pysteps.readthedocs.io/en/stable/generated/pysteps.nowcasts.steps.forecast.html) |
| [pySTEPS](https://doi.org/10.5194/gmd-12-4185-2019) | GMD 2019 | Open-source radar extrapolation, stochastic ensemble nowcasting, and verification. | [Project code](https://github.com/pySTEPS/pysteps) |
| [rainymotion](https://doi.org/10.5194/gmd-12-1387-2019) | GMD 2019 | Optical-flow extrapolation baselines for radar-based precipitation nowcasting. | [Code](https://github.com/hydrogo/rainymotion) |
| [LINDA](https://doi.org/10.1175/JTECH-D-21-0013.1) | JTECH 2021 | Lagrangian extrapolation with localized precipitation growth and decay. | [pySTEPS implementation](https://pysteps.readthedocs.io/en/stable/generated/pysteps.nowcasts.linda.forecast.html) |

### Implicit spatiotemporal sequence models

This group includes generic spatiotemporal backbones evaluated on radar benchmarks in later work.

#### Recurrent memory

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [ConvLSTM](https://proceedings.neurips.cc/paper/2015/hash/07563a3fe3bbe7e3ba84431ad9d055af-Abstract.html) | NeurIPS 2015 | Convolutional recurrence for radar sequence prediction. | — |
| [PredRNN](https://proceedings.neurips.cc/paper_files/paper/2017/hash/e5f6ad6ce374177eef023bf5d0c018b6-Abstract.html) | NeurIPS 2017 | Recurrent spatiotemporal memory for sequence prediction. | [Author PyTorch implementation](https://github.com/thuml/predrnn-pytorch) |
| [TrajGRU](https://proceedings.neurips.cc/paper_files/paper/2017/hash/a6db4ed04f1621a119799fd3d7545d3d-Abstract.html) | NeurIPS 2017 | Location-dependent recurrent connections and the HKO-7 benchmark. | [Code and benchmark](https://github.com/sxjscience/HKO-7) |
| [PredRNN++](https://proceedings.mlr.press/v80/wang18b.html) | ICML 2018 | Uses causal LSTMs and a gradient highway for deep-in-time sequence prediction. | [Code](https://github.com/thuml/predrnn-pp) |
| [E3D-LSTM](https://openreview.net/forum?id=B1lKS2AqtX) | ICLR 2019 | Combines three-dimensional convolutions with attention over recurrent memory. | [Code](https://github.com/google/e3d_lstm) |
| [MIM](https://openaccess.thecvf.com/content_CVPR_2019/html/Wang_Memory_in_Memory_A_Predictive_Neural_Network_for_Learning_Higher-Order_CVPR_2019_paper.html) | CVPR 2019 | Differential recurrent memories for nonstationary spatiotemporal sequences. | [Code](https://github.com/Yunbo426/MIM) |
| [3D-ConvLSTM](https://doi.org/10.3390/rs14174256) | Remote Sens. 2022 | Extrapolates gridded volumetric reflectivity with three-dimensional convolutional recurrence. | [Code](https://github.com/snl123/3D-storm-nowcasting) |
| [PredRNN-V2](https://doi.org/10.1109/tpami.2022.3165153) | IEEE TPAMI 2023 | Adds memory decoupling and reverse scheduled sampling to recurrent spatiotemporal prediction. | [Code](https://github.com/thuml/predrnn-pytorch) |
| [MSIM–MIM](https://doi.org/10.1002/met.70090) | Meteorol. Appl. 2025 | Adds multiscale feature extraction and spatiotemporal interactions to recurrent radar echo prediction. | — |

#### CNNs, Fourier mixing, and attention

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [RainNet](https://doi.org/10.5194/gmd-13-2631-2020) | GMD 2020 | Convolutional rainfall nowcasting on German radar composites. | [Code](https://github.com/hydrogo/rainnet) |
| [SmaAt-UNet](https://doi.org/10.1016/j.patrec.2021.01.036) | Pattern Recognit. Lett. 2021 | Uses depthwise separable convolutions and attention in a compact U-Net for rainfall nowcasting. | [Paper snapshot](https://github.com/HansBambel/SmaAt-UNet/tree/snapshot-paper) |
| [Earthformer](https://proceedings.neurips.cc/paper_files/paper/2022/hash/a2affd71d15e8fedffe18d0219f4837a-Abstract-Conference.html) | NeurIPS 2022 | Cuboid attention with global communication and SEVIR nowcasting experiments. | [Code](https://github.com/amazon-science/earth-forecasting-transformer) |
| [SimVP](https://openaccess.thecvf.com/content/CVPR2022/html/Gao_SimVP_Simpler_Yet_Better_Video_Prediction_CVPR_2022_paper.html) | CVPR 2022 | A general convolutional encoder–translator–decoder for spatiotemporal prediction. | [Code](https://github.com/A4Bio/SimVP) |
| [EarthFarseer](https://doi.org/10.1609/aaai.v38i14.29521) | AAAI 2024 | Combines local convolutions and global Fourier mixing in a parallel forecasting architecture. | [Code](https://github.com/Alexander-wu/EarthFarseer) |
| [RadarNet](https://doi.org/10.1016/j.neucom.2024.127665) | Neurocomputing 2024 | Encodes spatial and temporal features in parallel for radar echo extrapolation. | — |
| [MPFNet](https://doi.org/10.1109/tgrs.2024.3496081) | IEEE TGRS 2024 | Fuses multiple radar products, including composite reflectivity and echo-top information. | — |
| [FACL](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b54532b0e57eb963b19e00583376cda3-Abstract-Conference.html) | NeurIPS 2024 | Fourier amplitude and correlation loss for existing deterministic backbones. | [Code](https://github.com/argenycw/FACL) |
| [TyrainNow](https://doi.org/10.1029/2025wr039897) | Water Resour. Res. 2025 | Forecasts landfalling typhoon rainfall from multiple radar products. | [STR-UNet implementation](https://github.com/Yhyyy-hhu/TyrainNow) · [Archive](https://doi.org/10.5281/zenodo.15860295) |
| [exPreCast](https://openreview.net/forum?id=fDknsQhSgm) | ICLR 2026 | Learns local precipitation patterns for forecasting extreme echoes. | [Code](https://github.com/tony890048/exPreCast) |

### Explicit motion, intensity, and storm-structure evolution

#### Advection and spectral separation

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [MotionRNN](https://openaccess.thecvf.com/content/CVPR2021/html/Wu_MotionRNN_A_Flexible_Model_for_Video_Prediction_With_Spacetime-Varying_Motions_CVPR_2021_paper.html) | CVPR 2021 | Models local motion trends and transient motion changes in spatiotemporal prediction. | [Code](https://github.com/thuml/MotionRNN) |
| [Lagrangian CNN](https://doi.org/10.1109/JSTARS.2023.3238016) | IEEE JSTARS 2023 | Learns precipitation growth and decay in a storm-following frame. | [Code](https://github.com/fmidev/lagrangian-convolutional-neural-network) |
| [AlphaPre](https://openaccess.thecvf.com/content/CVPR2025/papers/Lin_AlphaPre_Amplitude-Phase_Disentanglement_Model_for_Precipitation_Nowcasting_CVPR_2025_paper.pdf) | CVPR 2025 | Separates spectral phase and amplitude to model displacement and intensity evolution. | [Partial SEVIR release](https://github.com/linkenghong/AlphaPre) |
| [MoCast / MoCast+](https://doi.org/10.1609/aaai.v40i19.38628) | AAAI 2026 | Decomposes turbulent transport and local rain-field evolution. MoCast+ adds diffusion sampling. | — |
| [SDIR](https://proceedings.mlr.press/v306/zhou26bn.html) | ICML 2026 | Predicts a low-frequency precipitation structure and iteratively refines high-frequency detail with spectral regularization. | [Code and weights](https://github.com/RuntimeWarning/SDIR) |

#### 3D structure and object evolution

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [STC-GS / GauMamba](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4d1344317478ad99ff5f4e414aeab689-Abstract-Conference.html) | ICLR 2025 | Forecasts volumetric radar echoes using temporally coherent 3D Gaussian representations. | [Code](https://github.com/Ziyeeee/STC-GS) |
| [StormMind](https://doi.org/10.1145/3770854.3783926) | KDD 2026 | Models horizontal storm evolution and directional coupling across vertical layers. | — |
| [TITAN-LSTM](https://doi.org/10.1029/2026jh001337) | JGR: Machine Learning and Computation 2026 | Uses radar storm-cell tracking and recurrent learning to predict cell motion and properties. | [Code and track data](https://zenodo.org/records/19022209) |
| [GeoRad-3D](https://neurips.cc/virtual/2026/poster/152938) | NeurIPS 2026, accepted poster | Separates 3D radar geometry transport from reflectivity evolution and uses conditional flow matching for reflectivity residuals. | — |

### Probabilistic and generative models

#### Grid-point distributions

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [MetNet](https://arxiv.org/abs/2003.12140) | arXiv preprint 2020 | Multimodal categorical precipitation probabilities for leads out to eight hours. | — |
| [MetNet-2](https://doi.org/10.1038/s41467-022-32483-x) | Nature Communications 2022 | Extended-range probabilistic precipitation forecasts using wide context and assimilated atmospheric information. | [Author notebook](https://github.com/google/ai-weather-climate/blob/main/metnet2/colab.ipynb) |
| [MetNet-3](https://arxiv.org/abs/2306.06079) | arXiv preprint 2023 | Learns from sparse and dense observations for precipitation and surface-weather forecasting. | — |
| [DEUCE](https://doi.org/10.5194/gmd-17-3839-2024) | GMD 2024 | Estimates aleatoric uncertainty and samples network weights to capture epistemic uncertainty in radar nowcasts. | [Code](https://github.com/fmidev/deuce-nowcasting) |
| [RainNet2024-S](https://doi.org/10.5194/nhess-25-41-2025) | NHESS 2025 | Predicts threshold exceedance for hourly rainfall accumulation directly. | [Code](https://github.com/hydrogo/the-rainnet2024-family) |
| [RainPro-8](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2c2f104b95306ab94058a97ba13b8927-Abstract-Conference.html) | ICLR 2026 | Discrete precipitation probabilities from radar and atmospheric context over eight hours. | [SEVIR training and extended-range examples](https://github.com/rafapablos/RainPro) |
| [Multi-quantile U-Net](https://arxiv.org/abs/2605.30122) | arXiv preprint 2026 | Predicts multiple conditional rainfall quantiles from radar history. | [Code](https://github.com/gijsvn/Multi-Quantile-Precipitation-Nowcasting) |

#### End-to-end field generation

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [DGMR](https://doi.org/10.1038/s41586-021-03854-z) | Nature 2021 | Conditional adversarial generation of coherent radar-based precipitation ensembles. | [Inference and examples](https://github.com/google-deepmind/deepmind-research/tree/master/nowcasting) |
| [MCVD](https://proceedings.neurips.cc/paper_files/paper/2022/hash/944618542d80a63bbec16dfbd2bd689a-Abstract-Conference.html) | NeurIPS 2022 | Uses masked conditioning for video diffusion prediction. The backbone is also evaluated in radar benchmarks. | [Code](https://github.com/voletiv/mcvd-pytorch) |
| [LDCast](https://arxiv.org/abs/2304.12891) | arXiv preprint 2023 | Latent diffusion ensembles conditioned on recent radar observations. | [Code](https://github.com/MeteoSwiss/ldcast) · [Data and weights](https://zenodo.org/records/7780914) |
| [PreDiff](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f82ba6a6b981fbbecf5f2ee5de7db39c-Abstract-Conference.html) | NeurIPS 2023 | Latent diffusion with knowledge alignment for probabilistic precipitation nowcasting. | [Code](https://github.com/gaozhihan/PreDiff) |
| [GPTCast](https://doi.org/10.5194/gmd-18-5351-2025) | GMD 2025 | Autoregressive sampling of discrete radar-derived precipitation tokens. | [Code](https://github.com/DSIP-FBK/GPTCast) |
| [EchoCast-3D](https://doi.org/10.1038/s41612-026-01407-7) | npj Climate and Atmospheric Science 2026 | Probabilistic forecasts of full radar volumes with a masked diffusion transformer. | Available on request per paper |
| [NowcastDiT](https://arxiv.org/abs/2609.37038) | arXiv preprint 2026 | Uses a diffusion transformer with a dynamics-aware noise prior and skill-based reward tuning. | — |
| [JWS](https://arxiv.org/abs/2610.12189) | arXiv preprint 2026 | Learns ensemble radar nowcasts with distributional diffusion and proper scoring rules. | [Project page](https://github.com/CompVis/jws) |

#### Two-stage cascades and postprocessing

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [TS-RainGAN](https://doi.org/10.1109/tgrs.2023.3295211) | IEEE TGRS 2023 | Predicts rainfall category masks and translates them into continuous rain intensities. | — |
| [AANet](https://doi.org/10.3390/s24154895) | Sensors 2024 | Refines dual-polarimetric convective nowcasts with stochastic inputs and adversarial training. | — |
| [DiffCast](https://openaccess.thecvf.com/content/CVPR2024/html/Yu_DiffCast_A_Unified_Framework_via_Residual_Diffusion_for_Precipitation_Nowcasting_CVPR_2024_paper.html) | CVPR 2024 | Learns conditional stochastic residuals around a deterministic prediction. | [Code](https://github.com/DeminYu98/DiffCast) |
| [CasCast](https://proceedings.mlr.press/v235/gong24a.html) | ICML 2024 | Combines a deterministic forecast with generative refinement of local detail. | [Code](https://github.com/OpenEarthLab/CasCast) |
| [PostCast](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d8557df79c386b00aea3a370c48a8ce5-Abstract-Conference.html) | ICLR 2025 | Estimates forecast blurriness and uses guided diffusion to refine existing precipitation nowcasts. | [Project](https://github.com/jasong-ovo/PostCast) |
| [G2Lcast](https://doi.org/10.1016/j.jhydrol.2026.135576) | J. Hydrol. 2026 | Uses wavelet features and global-to-local adversarial refinement to recover rainfall detail. | — |
| [DuoCast](https://doi.org/10.1609/aaai.v40i46.41294) | AAAI 2026 | Uses two diffusion stages to model low-frequency rain-field evolution and fine-scale variability. | [Code](https://github.com/ph-w2000/DuoCast) |
| [MW-Nowcast](https://arxiv.org/abs/2609.34836) | arXiv preprint 2026 | Combines a deterministic forecast with member-specific stochastic residuals for six-hour ensembles. | — |

#### Flow matching and rectified flows

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [PercpCast](https://proceedings.mlr.press/v267/feng25h.html) | ICML 2025 | Combines a posterior-mean estimate, rectified flow, and lead-dependent frame sampling. | [Experimental code](https://github.com/fengwzh/PercpCast) |
| [FlowCast](https://proceedings.iclr.cc/paper_files/paper/2026/hash/fe112a9042ed19ec515ed700d394a8bb-Abstract-Conference.html) | ICLR 2026 | Conditional flow matching for ensemble precipitation nowcasting. | [Code](https://github.com/b-rbmp/FlowCast) |
| [Weather-RF](https://openaccess.thecvf.com/content/CVPR2026/papers/Schusterbauer_Probabilistic_Precipitation_Nowcasting_with_Rectified_Flow_Transformers_CVPR_2026_paper.pdf) | CVPR 2026 | Latent rectified flow transformers and ensemble refinement on SEVIR. | [Code](https://github.com/CompVis/weather-rf) |
| [LangPrecip](https://proceedings.mlr.press/v306/ling26a.html) | ICML 2026 | Conditions rectified-flow precipitation prediction on radar-derived language descriptions of storm motion. | [Dataset release](https://github.com/UESTC-LXD/LangPrecip) |
| [PDRF](https://proceedings.mlr.press/v306/luo26l.html) | ICML 2026 | Uses data-space rectified flow and semi-Lagrangian guidance to preserve coherent transport in radar nowcasts. | — |

### Physical priors, microphysics, and environmental conditioning

#### PDE and continuity constraints

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [PhyDNet](https://openaccess.thecvf.com/content_CVPR_2020/html/Le_Guen_Disentangling_Physical_Dynamics_From_Unknown_Factors_for_Unsupervised_Video_CVPR_2020_paper.html) | CVPR 2020 | General video prediction with a latent PDE branch and a learned residual branch. | [Code](https://github.com/vincent-leguen/PhyDNet) |
| [NowcastNet](https://doi.org/10.1038/s41586-023-06184-4) | Nature 2023 | Combines a continuity-based evolution module with conditional generative refinement of radar-driven precipitation forecasts. | [Code Ocean capsule](https://doi.org/10.24433/CO.0832447.v1) |
| [LUPIN](https://doi.org/10.1016/j.acags.2025.100296) | Appl. Comput. Geosci. 2025 | Learns differentiable Lagrangian alignment and advection for continuity-consistent precipitation prediction. | [Code](https://github.com/kinit-sk/LUPIN) · [Data](https://doi.org/10.17632/whwgrycztz.1) |
| [MPFormer](https://doi.org/10.1145/3711896.3737061) | KDD 2025 | Combines multiscale physics-informed attention with spatiotemporal feature adaptation for extreme precipitation forecasting. | — |
| [Nowcast3D](https://arxiv.org/abs/2511.04659v5) | arXiv preprint 2025, revised 2026 | Couples a 3D gray-box evolution model with stochastic reconstruction. | [Code](https://github.com/Huaguan-Chen/Nowcast3D) |
| [GenLUPIN](https://doi.org/10.1109/access.2026.3730270) | IEEE Access 2026 | Models precipitation ensembles with score-based diffusion in a Lagrangian frame. | [Inference, evaluation, and weights](https://github.com/FarrasArchi/Generative_LUPIN) |

#### Polarimetry and microphysics

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [FURENet](https://doi.org/10.1029/2021GL095302) | GRL 2021 | Uses differential reflectivity and specific differential phase to predict convective echo development. | [Author data](https://zenodo.org/records/5109403) |
| [FURECast](https://doi.org/10.1029/2025GL120431) | GRL 2026 | Adds 3D polarimetric inputs and a microphysical self-consistency loss. | [Preprocessing and consistency code](https://doi.org/10.5281/zenodo.17550278) |
| [MRKAN](https://doi.org/10.3390/rs18020372) | Remote Sens. 2026 | Uses multiscale Mamba and KAN blocks for joint extrapolation of single-level dual-polarization radar variables. | — |
| [PIEE](https://doi.org/10.1016/j.jhydrol.2026.134947) | J. Hydrol. 2026 | Fuses reflectivity, dual-polarization variables, and Doppler spectrum width to extrapolate echoes. | — |
| [MeteoLogist](https://arxiv.org/abs/2605.24067) | arXiv preprint 2026 | Integrates Doppler-derived and polarimetric cues for single-level convective reflectivity prediction. | — |

#### Cross-sensor and NWP conditioning

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [Thunderstorm multi-hazard fusion](https://doi.org/10.1029/2022GL101626) | GRL 2023 | Compares input combinations for short-term probabilistic heavy-precipitation, hail, and lightning forecasts. | [Code](https://github.com/MeteoSwiss/c4dl-multi) |
| [PDDN](https://doi.org/10.1029/2024GL110832) | GRL 2024 | Conditions a two-stage diffusion forecast on WRF atmospheric fields. | [Code archive](https://zenodo.org/records/11091160) |
| [CM-STJointNet](https://doi.org/10.1109/tgrs.2024.3452767) | IEEE TGRS 2024 | Uses joint radar and infrared satellite features to predict precipitation evolution. | — |
| [Yu et al. multisource nowcasting](https://doi.org/10.1609/aaai.v39i27.35077) | AAAI 2025 | Uses radar, satellite, and lightning inputs with a flow-based refinement adaptor for long-sequence forecasting. | — |
| [M4Caster](https://doi.org/10.1016/j.neucom.2025.130621) | Neurocomputing 2025 | Fuses radar and satellite sequences across sources and spatial and temporal scales. | — |
| [CastDiffuser](https://doi.org/10.1016/j.neucom.2025.132435) | Neurocomputing 2026 | Refines a preliminary radar forecast with satellite-conditioned latent diffusion. | — |
| [GRENet](https://doi.org/10.1029/2025GL120787) | GRL 2026 | Uses GNSS zenith total delay as a moisture-related predictor in radar extrapolation. | [Code, weights, and samples](https://zenodo.org/records/11560475) |
| [StormInsight](https://proceedings.mlr.press/v306/chen26aa.html) | ICML 2026 | Combines radar, satellite, station, and environmental fields to model vertical storm evolution. | [Code and benchmark](https://huggingface.co/datasets/Wow28/StormInsight) |

### Pretrained and generalist foundation models

The first subgroup covers radar nowcasting. The atmospheric backbones are related transfer and downscaling resources.

#### Radar pretraining and generalist models

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [WeatherGFM](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c897d8f3be030344949de9bd93d8274e-Abstract-Conference.html) | ICLR 2025 | Generalist visual in-context learning that includes radar precipitation nowcasting tasks. | [Code](https://github.com/xiangyu-mm/WeatherGFM) · [Weights](https://huggingface.co/xiangyu556677/WeatherGFM) |
| [Typhoon radar AE/MAE](https://doi.org/10.1029/2025JH001191) | JGR: Machine Learning and Computation 2026 | Compares reconstruction and masked radar pretraining for regional typhoon echo forecasting. | [U-Net code](https://doi.org/10.5281/zenodo.15860295) · [Data](https://doi.org/10.5281/zenodo.15105144) |

#### Atmospheric backbones

| Work | Venue and year | Idea | Author resources |
| --- | --- | --- | --- |
| [ClimaX](https://proceedings.mlr.press/v202/nguyen23a.html) | ICML 2023 | Variable-aware global weather and climate pretraining with adaptation to downstream tasks. | [Archived code](https://github.com/microsoft/ClimaX) |
| [Prithvi-WxC](https://arxiv.org/abs/2409.13598) | arXiv preprint 2024 | Masked multivariable pretraining on atmospheric reanalysis, with downstream tasks including downscaling. | [Code](https://github.com/NASA-IMPACT/Prithvi-WxC) |
| [Aurora](https://doi.org/10.1038/s41586-025-09005-y) | Nature 2025 | Earth-system pretraining with regional and task-specific atmospheric fine-tuning. | [Code](https://github.com/microsoft/aurora) |
