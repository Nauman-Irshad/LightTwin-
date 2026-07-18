
LightTwin: Lightweight Spatio-Temporal Reconstruction for Traffic Digital Twins under Sensor Outages

LightTwin is a lightweight spatio-temporal reconstruction framework designed to maintain reliable traffic Digital Twin states when roadside sensor observations become incomplete or unavailable.

Traffic Digital Twins depend on continuous updates from loop detectors,
roadside units, and communication infrastructure. Sensor malfunction,
temporary communication interruption, packet loss, or persistent sensor
failure can reduce the Digital Twin's visibility over parts of the road
network and compromise congestion monitoring. LightTwin addresses this
problem by reconstructing missing virtual road states using complementary
spatial and temporal information.

Unlike conventional traffic-imputation methods that primarily focus on
completing missing database entries, LightTwin treats missing sensor streams
as degradation of the operational Digital Twin state. The objective is
therefore not only to reduce numerical reconstruction error, but also to
preserve the Digital Twin's usefulness for congestion awareness and
traffic-state monitoring.

## Framework Overview

LightTwin constructs a trace-driven traffic Digital Twin in which:

- roadside traffic sensors are represented as virtual nodes;
- historical traffic measurements form time-evolving virtual states;
- correlations between sensors define a virtual sensor graph;
- observation masks describe which traffic states are available or missing;
- reconstructed states are returned to the Digital Twin for monitoring and
  decision support.

The reconstruction framework combines multiple lightweight components:

1. **Graph-based spatial prefill**  
   Missing observations are initially estimated using available readings from
   highly correlated neighboring sensors.

2. **Temporal autoencoding**  
   Historical traffic windows are used to learn temporal traffic evolution
   and recover missing sequence information.

3. **Mask-aware neural residual correction**  
   A neural reconstruction branch refines the graph-assisted estimate by
   predicting residual corrections rather than regenerating the complete
   traffic state from scratch.

4. **Validation-calibrated fusion**  
   Candidate reconstructions are combined using fusion weights selected on
   validation data for each outage regime and missing-data ratio.

This design avoids iterative diffusion-style sampling and very large
end-to-end graph architectures while retaining spatial, temporal, and
mask-aware reconstruction capabilities.

## Supported Outage Scenarios

LightTwin evaluates three practically relevant missing-observation regimes:

- Random missing: isolated packet losses or occasional missing reports;
- Block missing: consecutive missing intervals caused by temporary communication interruption or delayed sensor updates;
- Sensor failure: persistent outage in which the complete stream of a selected sensor is unavailable.

The implementation evaluates missing- or outage-ratio values of 10%, 30%, 50%, and 70%.

## Dataset

The framework is evaluated using the **METR-LA traffic-speed dataset**.

METR-LA contains:

- 207 traffic loop detectors;
- 34,272 traffic-speed observations;
- measurements sampled at five-minute intervals;
- one-hour input windows consisting of 12 time steps.

The data is chronologically divided into:

- 70% training data;
- 10% validation data;
- 20% testing data.

A virtual traffic graph is learned from training-set sensor correlations.
For each sensor, the most strongly correlated sensors are selected as its
virtual neighbors.

## Compared Methods

The experimental pipeline includes statistical, temporal, spatial, and
hybrid reconstruction approaches:

- Mean filling
- Forward filling
- Linear interpolation
- GraphKNN
- Hybrid prefill
- Temporal Autoencoder
- LightTwin-Neural
- LightTwin-Full

LightTwin-Neural applies graph-assisted temporal reconstruction with
mask-aware residual correction.

LightTwin-Full performs validation-calibrated fusion over complementary
reconstruction methods so that the Digital Twin can adapt its recovery
strategy to the observed outage pattern.

## Evaluation Metrics

The framework evaluates both reconstruction quality and operational Digital
Twin utility.

Primary metrics include:

- Mean Absolute Error (MAE)
- Root Mean Square Error (RMSE)
- Normalized MAE
- Congestion accuracy
- Congestion F1-score
- Reconstruction runtime

MAE measures numerical traffic-state reconstruction accuracy, while
congestion F1 evaluates whether the reconstructed Digital Twin remains useful
for identifying congested road segments.

## Main Findings

The experimental results show that simple interpolation remains effective for
short and isolated missing observations. However, its performance degrades
substantially when an entire sensor stream is unavailable.

Under persistent sensor-failure conditions, LightTwin benefits from combining
historical temporal patterns with information from correlated sensors.
LightTwin-Full achieves the best or tied-best MAE in most evaluated
sensor-failure settings and maintains strong congestion-monitoring utility.

LightTwin-Full also remains effective under block-missing conditions,
particularly at severe outage ratios, where consecutive missing updates make
local interpolation less reliable.

These findings indicate that traffic Digital Twin maintenance requires
outage-aware reconstruction rather than reliance on a single universal
imputation method.

## Repository Contents

LightTwin/
├── LightTwin_Notebook.ipynb
├── lighttwin_results.zip
├── colab_run_link.txt
└── README.md
