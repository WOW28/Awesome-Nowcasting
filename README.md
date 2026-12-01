# Awesome Nowcasting

A curated list of datasets, papers, and author-released code for **radar-based precipitation nowcasting**. The focus is on forecasts at 0–3 h, with selected longer-lead studies that connect radar nowcasting to multimodal short-range forecasting.

- [Datasets](#datasets)
- [Models](#models)

## Datasets

| Resource | Region and type | Radar target or product | Access |
| --- | --- | --- | --- |
| HKO-7 | Hong Kong radar benchmark | Single-height CAPPI sequences with online and offline protocols. | [Benchmark, paper, and data instructions](https://github.com/sxjscience/HKO-7) |
| SEVIR | United States storm-event benchmark | Radar-derived VIL alongside satellite and lightning observations. | [Data](https://registry.opendata.aws/sevir/) · [Benchmark code](https://github.com/MIT-AI-Accelerator/neurips-2020-sevir) |
| MeteoNet | Two regional domains in France | Radar reflectivity and rainfall products alongside stations, satellites, and weather models. | [Data and documentation](https://github.com/meteofrance/meteonet) |
| NOAA NEXRAD Level II | United States volume-scan archive | Reflectivity, radial velocity, spectrum width, and dual-polarization moments where available. | [NCEI overview](https://www.ncei.noaa.gov/products/radar/next-generation-weather-radar) · [Cloud archive](https://registry.opendata.aws/noaa-nexrad/) |
| NOAA MRMS | Multi-radar/multi-sensor product suite | Gridded radar mosaics and radar-based or gauge-adjusted precipitation products. | [Product documentation](https://www.nssl.noaa.gov/projects/mrms/) · [Data access](https://mrms.nssl.noaa.gov/) |
| RADKLIM | Germany reprocessed radar archive | Five-minute and hourly radar-derived precipitation products. | [DWD landing page](https://opendatat.dwd.de/climate_environment/CDC/help/landing_pages/doi_landingpage_RADKLIM_RW_V2017.002-en.html) |
| NJU-CPOL | China polarimetric radar event data | C-band radar observations for studying convective evolution and polarimetric nowcasting. | [Released data used by FURENet](https://zenodo.org/records/5109403) |
| StormBench | United States and France multimodal benchmark | Region-specific radar products paired with satellite, station, and reanalysis fields. | [Download](https://huggingface.co/datasets/Wow28/StormInsight) · [Protocol](https://proceedings.mlr.press/v306/chen26aa.html) |
| CIDS | Southeastern China convective-initiation dataset | Radar-derived convective-cell labels and collocated satellite features. | [Paper](https://doi.org/10.1038/s41597-026-06902-3) · [Data](https://doi.org/10.57760/sciencedb.30286) |
| Weather4cast | European challenge data | Satellite inputs and radar-derived rainfall targets in the 2023 challenge. | [2023 challenge data](https://weather4cast.net/neurips2023/get-the-data/) |

Radar measurements, radar-derived surface rainfall, and gauge-adjusted products define different targets. For cross-paper comparisons, record the target and units, spatial support, sampling and split, cadence, and lead times. For additional predictors, record the input availability at forecast issue time.

## Models

Model families: [Classical baselines](#classical-baselines) · [Implicit sequences](#implicit-spatiotemporal-sequence-models) · [Explicit evolution](#explicit-motion-intensity-and-storm-structure-evolution) · [Probabilistic and generative](#probabilistic-and-generative-models) · [Physical priors and conditioning](#physical-priors-microphysics-and-environmental-conditioning) · [Pretrained and generalist](#pretrained-and-generalist-foundation-models)

Each work appears under its main contribution. The code column links to author or project releases. **—** indicates that an author release has yet to be verified for this list. Preprints are marked explicitly. Published references use the venue year.

### Classical baselines

| Work | Venue and year | Idea | Code |
| --- | --- | --- | --- |
| [STEPS](https://doi.org/10.1256/qj.04.100) | QJRMS 2006 | Probabilistic radar extrapolation with scale-dependent stochastic perturbations and NWP blending. | [pySTEPS implementation](https://pysteps.readthedocs.io/en/stable/generated/pysteps.nowcasts.steps.forecast.html) |
| [pySTEPS](https://doi.org/10.5194/gmd-12-4185-2019) | GMD 2019 | Open-source radar extrapolation, stochastic ensemble nowcasting, and verification. | [Project code](https://github.com/pySTEPS/pysteps) |
| [rainymotion](https://doi.org/10.5194/gmd-12-1387-2019) | GMD 2019 | Optical-flow extrapolation baselines for radar-based precipitation nowcasting. | [Code](https://github.com/hydrogo/rainymotion) |
| [LINDA](https://doi.org/10.1175/JTECH-D-21-0013.1) | JTECH 2021 | Lagrangian extrapolation with localized precipitation growth and decay. | [pySTEPS implementation](https://pysteps.readthedocs.io/en/stable/generated/pysteps.nowcasts.linda.forecast.html) |

### Implicit spatiotemporal sequence models

| Work | Venue and year | Idea | Code |
| --- | --- | --- | --- |
| [ConvLSTM](https://proceedings.neurips.cc/paper/2015/hash/07563a3fe3bbe7e3ba84431ad9d055af-Abstract.html) | NeurIPS 2015 | Convolutional recurrence for radar sequence prediction. | — |
| [TrajGRU](https://proceedings.neurips.cc/paper_files/paper/2017/hash/a6db4ed04f1621a119799fd3d7545d3d-Abstract.html) | NeurIPS 2017 | Location-dependent recurrent connections and the HKO-7 benchmark. | [Code and benchmark](https://github.com/sxjscience/HKO-7) |
| [PredRNN](https://proceedings.neurips.cc/paper_files/paper/2017/hash/e5f6ad6ce374177eef023bf5d0c018b6-Abstract.html) | NeurIPS 2017 | Recurrent spatiotemporal memory for sequence prediction. | [Author PyTorch implementation](https://github.com/thuml/predrnn-pytorch) |
| [MIM](https://openaccess.thecvf.com/content_CVPR_2019/html/Wang_Memory_in_Memory_A_Predictive_Neural_Network_for_Learning_Higher-Order_CVPR_2019_paper.html) | CVPR 2019 | Differential recurrent memories for nonstationary spatiotemporal sequences. | [Code](https://github.com/Yunbo426/MIM) |
| [RainNet](https://doi.org/10.5194/gmd-13-2631-2020) | GMD 2020 | Convolutional rainfall nowcasting on German radar composites. | [Code](https://github.com/hydrogo/rainnet) |
| [SimVP](https://openaccess.thecvf.com/content/CVPR2022/html/Gao_SimVP_Simpler_Yet_Better_Video_Prediction_CVPR_2022_paper.html) | CVPR 2022 | A general convolutional encoder–translator–decoder for spatiotemporal prediction. | [Code](https://github.com/A4Bio/SimVP) |
| [Earthformer](https://proceedings.neurips.cc/paper_files/paper/2022/hash/a2affd71d15e8fedffe18d0219f4837a-Abstract-Conference.html) | NeurIPS 2022 | Cuboid attention with global communication and SEVIR nowcasting experiments. | [Code](https://github.com/amazon-science/earth-forecasting-transformer) |
| [FACL](https://proceedings.neurips.cc/paper_files/paper/2024/hash/b54532b0e57eb963b19e00583376cda3-Abstract-Conference.html) | NeurIPS 2024 | Fourier amplitude and correlation loss for existing deterministic backbones. | [Code](https://github.com/argenycw/FACL) |
| [exPreCast](https://openreview.net/forum?id=fDknsQhSgm) | ICLR 2026 | Learns local precipitation patterns for forecasting extreme echoes. | [Code](https://github.com/tony890048/exPreCast) |

### Explicit motion, intensity, and storm-structure evolution

| Work | Venue and year | Idea | Code |
| --- | --- | --- | --- |
| [MotionRNN](https://openaccess.thecvf.com/content/CVPR2021/html/Wu_MotionRNN_A_Flexible_Model_for_Video_Prediction_With_Spacetime-Varying_Motions_CVPR_2021_paper.html) | CVPR 2021 | Models local motion trends and transient motion changes in spatiotemporal prediction. | [Code](https://github.com/thuml/MotionRNN) |
| [Lagrangian CNN](https://doi.org/10.1109/JSTARS.2023.3238016) | IEEE JSTARS 2023 | Learns precipitation growth and decay in a storm-following frame. | [Code](https://github.com/fmidev/lagrangian-convolutional-neural-network) |
| [AlphaPre](https://openaccess.thecvf.com/content/CVPR2025/papers/Lin_AlphaPre_Amplitude-Phase_Disentanglement_Model_for_Precipitation_Nowcasting_CVPR_2025_paper.pdf) | CVPR 2025 | Separates spectral phase and amplitude to model displacement and intensity evolution. | [Partial SEVIR release](https://github.com/linkenghong/AlphaPre) |
| [STC-GS / GauMamba](https://proceedings.iclr.cc/paper_files/paper/2025/hash/4d1344317478ad99ff5f4e414aeab689-Abstract-Conference.html) | ICLR 2025 | Forecasts volumetric radar echoes using temporally coherent 3D Gaussian representations. | — |
| [StormMind](https://doi.org/10.1145/3770854.3783926) | KDD 2026 | Models horizontal storm evolution and directional coupling across vertical layers. | — |

### Probabilistic and generative models

| Work | Venue and year | Idea | Code |
| --- | --- | --- | --- |
| [MetNet](https://arxiv.org/abs/2003.12140) | arXiv preprint 2020 | Multimodal categorical precipitation probabilities for leads out to eight hours. | — |
| [DGMR](https://doi.org/10.1038/s41586-021-03854-z) | Nature 2021 | Conditional adversarial generation of coherent radar-based precipitation ensembles. | [Inference and examples](https://github.com/google-deepmind/deepmind-research/tree/master/nowcasting) |
| [MetNet-2](https://doi.org/10.1038/s41467-022-32483-x) | Nature Communications 2022 | Extended-range probabilistic precipitation forecasts using wide context and assimilated atmospheric information. | — |
| [LDCast](https://arxiv.org/abs/2304.12891) | arXiv preprint 2023 | Latent diffusion ensembles conditioned on recent radar observations. | [Code](https://github.com/MeteoSwiss/ldcast) |
| [MetNet-3](https://arxiv.org/abs/2306.06079) | arXiv preprint 2023 | Learns from sparse and dense observations for precipitation and surface-weather forecasting. | — |
| [PreDiff](https://proceedings.neurips.cc/paper_files/paper/2023/hash/f82ba6a6b981fbbecf5f2ee5de7db39c-Abstract-Conference.html) | NeurIPS 2023 | Latent diffusion with knowledge alignment for probabilistic precipitation nowcasting. | [Code](https://github.com/gaozhihan/PreDiff) |
| [DiffCast](https://openaccess.thecvf.com/content/CVPR2024/html/Yu_DiffCast_A_Unified_Framework_via_Residual_Diffusion_for_Precipitation_Nowcasting_CVPR_2024_paper.html) | CVPR 2024 | Learns conditional stochastic residuals around a deterministic prediction. | [Code](https://github.com/DeminYu98/DiffCast) |
| [CasCast](https://proceedings.mlr.press/v235/gong24a.html) | ICML 2024 | Combines a deterministic forecast with generative refinement of local detail. | [Code](https://github.com/OpenEarthLab/CasCast) |
| [GPTCast](https://doi.org/10.5194/gmd-18-5351-2025) | GMD 2025 | Autoregressive sampling of discrete radar-derived precipitation tokens. | [Code](https://github.com/DSIP-FBK/GPTCast) |
| [EchoCast-3D](https://doi.org/10.1038/s41612-026-01407-7) | npj Climate and Atmospheric Science 2026 | Probabilistic forecasts of full radar volumes with a masked diffusion transformer. | Available on request per paper |
| [FlowCast](https://arxiv.org/abs/2511.09731) | ICLR 2026 | Conditional flow matching for ensemble precipitation nowcasting. | [Code](https://github.com/b-rbmp/FlowCast) |
| [RainPro-8](https://proceedings.iclr.cc/paper_files/paper/2026/hash/2c2f104b95306ab94058a97ba13b8927-Abstract-Conference.html) | ICLR 2026 | Discrete precipitation probabilities from radar and atmospheric context over eight hours. | [SEVIR training and extended-range examples](https://github.com/rafapablos/RainPro) |
| [Weather-RF](https://openaccess.thecvf.com/content/CVPR2026/papers/Schusterbauer_Probabilistic_Precipitation_Nowcasting_with_Rectified_Flow_Transformers_CVPR_2026_paper.pdf) | CVPR 2026 | Latent rectified flow transformers and ensemble refinement on SEVIR. | [Code](https://github.com/CompVis/weather-rf) |

### Physical priors, microphysics, and environmental conditioning

| Work | Venue and year | Idea | Code |
| --- | --- | --- | --- |
| [PhyDNet](https://openaccess.thecvf.com/content_CVPR_2020/html/Le_Guen_Disentangling_Physical_Dynamics_From_Unknown_Factors_for_Unsupervised_Video_CVPR_2020_paper.html) | CVPR 2020 | General video prediction with a latent PDE branch and a learned residual branch. | [Code](https://github.com/vincent-leguen/PhyDNet) |
| [FURENet](https://doi.org/10.1029/2021GL095302) | GRL 2021 | Uses differential reflectivity and specific differential phase to predict convective echo development. | — |
| [NowcastNet](https://doi.org/10.1038/s41586-023-06184-4) | Nature 2023 | Combines a continuity-based evolution module with conditional generative refinement of radar-driven precipitation forecasts. | [Code Ocean capsule](https://doi.org/10.24433/CO.0832447.v1) |
| [Thunderstorm multi-hazard fusion](https://doi.org/10.1029/2022GL101626) | GRL 2023 | Compares input combinations for short-term probabilistic heavy-precipitation, hail, and lightning forecasts. | [Code](https://github.com/MeteoSwiss/c4dl-multi) |
| [PDDN](https://doi.org/10.1029/2024GL110832) | GRL 2024 | Conditions a two-stage diffusion forecast on WRF atmospheric fields. | [Code archive](https://zenodo.org/records/11091160) |
| [FURECast](https://doi.org/10.1029/2025GL120431) | GRL 2026 | Adds 3D polarimetric inputs and a microphysical self-consistency loss. | [Preprocessing and consistency code](https://doi.org/10.5281/zenodo.17550278) |
| [GRENet](https://doi.org/10.1029/2025GL120787) | GRL 2026 | Uses GNSS zenith total delay as a moisture-related predictor in radar extrapolation. | [Code, weights, and samples](https://zenodo.org/records/11560475) |
| [MeteoLogist](https://arxiv.org/abs/2605.24067) | arXiv preprint 2026 | Integrates Doppler-derived and polarimetric cues to forecast convective reflectivity. | — |
| [Nowcast3D](https://arxiv.org/abs/2511.04659v5) | arXiv preprint 2025, revised 2026 | Couples a 3D gray-box evolution model with stochastic reconstruction. | [Code](https://github.com/Huaguan-Chen/Nowcast3D) |
| [StormInsight](https://proceedings.mlr.press/v306/chen26aa.html) | ICML 2026 | Combines radar, satellite, station, and environmental fields to model vertical storm evolution. | [Code and benchmark](https://huggingface.co/datasets/Wow28/StormInsight) |

### Pretrained and generalist foundation models

| Work | Venue and year | Idea | Code |
| --- | --- | --- | --- |
| [WeatherGFM](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c897d8f3be030344949de9bd93d8274e-Abstract-Conference.html) | ICLR 2025 | Generalist visual in-context learning that includes radar precipitation nowcasting tasks. | [Code](https://github.com/xiangyu-mm/WeatherGFM) · [Weights](https://huggingface.co/xiangyu556677/WeatherGFM) |
| [Self-supervised typhoon radar nowcasting](https://doi.org/10.1029/2025JH001191) | JGR: Machine Learning and Computation 2026 | Compares reconstruction and masked radar pretraining for regional typhoon echo forecasting. | — |
