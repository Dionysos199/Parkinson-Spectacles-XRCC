# Parkinson Spectacles

**A finger-tapping test for Parkinson's, seen through AR glasses.** Team prototype from the XRCC Berlin 2026 hackathon, with Snap Spectacles.

In a finger-tapping test, a patient taps thumb and index finger together while a clinician watches and rates the movement. The rating depends on the eye of the person watching. This prototype asks whether AR glasses could record the same movement while the hands stay free, and give the clinician a second opinion.

The team included two people who work at a Parkinson's assessment centre. The idea came from their daily practice.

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

## Interaction

- **No buttons.** You start the recording by holding a hand gesture. The same hand that is tested also controls the test.
- **A short grace period.** Hand tracking drops out for a moment now and then. The timer waits a third of a second before it cancels, so a flicker doesn't send you back to the start.
- **Clear states.** A red hand means not ready, a green hand means the gesture is recognised.
- **A result you can read at a glance.** One word and one colour, from green for normal to red for moderate or severe. The detailed values stand below it.

## My part

I built the glasses side in Lens Studio: hand tracking, gesture start, recording, sending the data and showing the result. I also found the existing assessment model that the prototype uses.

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
