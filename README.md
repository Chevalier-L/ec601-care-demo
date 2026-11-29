# EC601 CARE · Streamlit deployment

This repository contains the Streamlit Community Cloud source for EC601’s
wheelchair navigation research demonstration. Plan and compare indoor routes,
replay matched synthetic blockage episodes, and browse the frozen recovery
results. The F3 page summarizes a separate Fixed Recovery reroute in ROS 2/Nav2
software-in-the-loop. Physical wheelchair and clinical validation remain future
work.

[Online Streamlit demo](https://ec601-care-demo.streamlit.app/) ·
[Main EC601 project, methods, tests, and reproducibility](https://github.com/Chevalier-L/recovery-aware-wheelchair-navigation-for-care-facilities-EC601)

![CARE poster decision flow](media/poster/care_decision_flow_compact.png)

## Run the app

Community Cloud uses branch `main`, Python 3.14 and main file
`src/wheelchair_navigation/streamlit_app.py`. Runtime dependencies are pinned in
`requirements.txt`. Run the following from this repository for a local instance.

```bash
python3.14 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m streamlit run src/wheelchair_navigation/streamlit_app.py
```

Open [the local app](http://localhost:8501) after startup. The hosted demo
prompts anonymous visitors to sign in with an authorized Streamlit account.
The F3 evidence view includes the simulation summary.

## Map attribution

The Clinic L1 JSON is a modified derivative of the Open-RMF simulated Clinic
map. EC601 selected and converted a subset of its L1 topology and added a
separate synthetic accessibility overlay. Its upstream revision is
`51c6463a0a14b7612c967bb9d5aa450231def8d4`.

[Upstream map](https://github.com/open-rmf/rmf_demos/blob/51c6463a0a14b7612c967bb9d5aa450231def8d4/rmf_demos_maps/maps/clinic/clinic.building.yaml) ·
[Apache 2.0 license for the imported map](data/external/open_rmf_clinic/LICENSE)
