# Parkinson Spectacles

**An experiment: can Snap Spectacles run a finger-tapping test for Parkinson's?** Team prototype from the XRCC Berlin 2026 hackathon.

In this test, a patient taps thumb and index finger together and a clinician rates the movement. The idea came from two teammates who work at a Parkinson's assessment centre. A model that rates the movement from video already existed. We tried to feed it with the hand tracking of AR glasses instead.

> Hackathon prototype. It is not a medical device and must not be used for diagnosis.

## How it works

```
Snap Spectacles (Lens Studio)         Python API (Flask)
Hold the start gesture for 2 s
Red hand turns green, countdown
Record 21 hand joints for 20 s   ->   POST /analyze_keypoints
                                      Prepare the movement data
                                      Run the FastEval model
Show severity and values         <-   Score from 0 to 3
```

## My part

I found the existing model and built the glasses side. It was my first project in Lens Studio, built fast and with AI coding tools. Most of the work was making parts fit that were not made for each other:

- **Different hands.** Spectacles tracks joints in 3D space, while the model expects 2D points from video. The data is rescaled and flattened before it is sent.
- **Different lengths.** Short recordings are stretched to 200 frames before the model sees them.
- **Tracking dropouts.** The start gesture survives short gaps, so a flicker doesn't cancel it.

| Path | Content |
|---|---|
| `Assets/HandJointDataCollector.js` | Recording the hand joints and sending them to the API |
| `Assets/Timer.js` | Gesture hold, grace period and countdown |
| `Assets/ResultsDisplay.js` | Showing the score |
| `backend/api.py` | Connection between the glasses and the model |
| `backend/src/` | FastEval pipeline by the original authors |

## Setup

**Backend**

```bash
cd backend
conda env create -f environment.yml
conda activate fp39
python api.py
```

The API runs at `http://localhost:5000`.

**Glasses**

Open the project in Lens Studio, set the address of the API in `HandJointDataCollector.js`, and push the lens to the Spectacles.

## Credits

The assessment model and the code in `backend/src/` come from [fast_eval_Parkinsonism](https://github.com/yuyuan871111/fast_eval_Parkinsonism) (Apache 2.0):

> Yang et al., *FastEval Parkinsonism: an instant deep learning-assisted video-based online system for Parkinsonian motor symptom evaluation*, NPJ Digital Medicine, 2024.
