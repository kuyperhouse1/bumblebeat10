
# Bumblebeat — Heart-Sound Stability (v2.3.2)

Adds two things that make scores feel right for real users:

1) **3× check-in consensus** — upload three short takes back-to-back; we show each score and the **median-of-3** as your result. This crushes random mic/placement noise.
2) **Per-user affine calibration** — after 4+ accepted Similar check-ins, we map raw similarity so your typical self-check lands near **98** and the lower end around **95**. Outliers/noisy takes don't get into calibration (gates must be off, status Similar).

Everything else from v2.3.1 stays: full whitening (PCA/Mahalanobis), spectral whitening, murmur delta, gates, details panel, and debug lines.

## Run locally
```bash
pip install -r requirements.txt
streamlit run bumblebeat_streamlit_app_v2_3_2.py
```
