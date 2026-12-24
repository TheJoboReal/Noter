---
tags:
  - lecture-slide
  - uni
course: Master
lecture: null
date: 2026-12-17
---

#### Definition
The [[Kalman Filter & Random Variables|kalman filter]] should keep running and not wait for image updates from the yolo algorithm, but just use the yolo outputs for truth updates or something. So the kalman filter will update at a rate the motor can handle by predicting, and then yolo will update at maybe 15-30 fps.


### Idea for gimbal
1. Run YOLO on the full frame.
    
2. Use the Kalman filter to predict where the target will appear next.
    
3. Crop a region around the predicted target.
    
4. Run detection on that crop at a higher effective resolution.
    
5. Update the Kalman filter with the new detection.