# Planned method

1. **Input:** phone video at 30 fps.
2. **Pose:** BlazePose (MediaPipe) finds 33 points per frame; the 13 main joints are kept (head, shoulders, elbows, wrists, hips, knees, ankles), because they also exist in UI-PRMD's Kinect skeletons.
3. **Clean and split:** centre on the hips, scale to body size, smooth, split into repetitions and resample each to 60 frames (60 × 13 × 3).
4. **Part A, graph classifier (ST-GCN):** correct or incorrect, with a probability.
5. **Part B, comparison with a correct reference repetition (DTW):** the difference in each joint angle shows the error.
6. **Feedback:** simple rules turn the largest error into an instruction.

**Data:** trained on KIMORE and UI-PRMD; tested on phone recordings of 10–15 healthy adult volunteers. Data is split by person.

**Baselines:** a 1D-CNN and classical machine learning (e.g. Random Forest on angle features).
