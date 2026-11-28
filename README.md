# EC601 CARE wheelchair navigation

This academic prototype presents indoor route comparison, schematic recovery
replay, and frozen synthetic research results. The F3 evidence page describes
one software-in-the-loop reroute. Clinical and physical wheelchair operation
require separate validation.

For Streamlit Community Cloud, use Python 3.14 and
`src/wheelchair_navigation/streamlit_app.py` as the main file path.
The root `requirements.txt` declares the runtime.

## Map attribution

The Clinic L1 JSON is a modified derivative of the Open-RMF simulated Clinic
map. EC601 selected a subset of the L1 topology and converted it to its graph
format. EC601 also supplied the separate synthetic accessibility overlay.
The Open-RMF source revision is `51c6463a0a14b7612c967bb9d5aa450231def8d4`.
[Upstream source](https://github.com/open-rmf/rmf_demos/blob/51c6463a0a14b7612c967bb9d5aa450231def8d4/rmf_demos_maps/maps/clinic/clinic.building.yaml) · [Apache 2.0 license](data/external/open_rmf_clinic/LICENSE)
