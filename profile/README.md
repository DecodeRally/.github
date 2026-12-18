<div align="center">

# 🏓 Pickleball Rally Decoder

**Turn raw pickleball video into rally-by-rally insight.**

Ball tracking · Shot detection · Shot analysis · Performance analytics

</div>

---

## What we do

Pickleball Rally Decoder builds open tools that watch a match and break it down automatically. We track the ball and players, detect each shot, and turn every rally into structured data that players and coaches can use.

## Core capabilities

- **Ball tracking:** Detect and follow the ball frame by frame, including fast and occluded moments.
- **Court and player detection:** Calibrate the court, locate players, and map positions to court coordinates.
- **Shot detection:** Find hits, bounces, and rally boundaries, and label serve, return, dink, drive, drop, volley, lob, and smash.
- **Shot analysis:** Estimate speed, placement, trajectory, spin proxies, and kitchen-line behavior.
- **Performance analysis:** Track unforced errors, winners, rally length, third-shot success, and serve/return stats per player and per match.

## Pipeline

1. **Ingest** match video from a phone or fixed camera.
2. **Detect** the court, players, paddles, and ball.
3. **Track** objects across frames and smooth the trajectories.
4. **Decode** events such as hits, bounces, faults, and points.
5. **Analyze** shots and performance, then export reports and visual overlays.

## Tech stack

Python · PyTorch · OpenCV · YOLO-style detectors · Tracking (Kalman / ByteTrack) · Pandas · Streamlit

## Get involved

- Browse the repos and open an issue for bugs or ideas.
- Contribute annotated footage or improve the models.
- Star the repos you find useful.

## License

Projects are open source unless noted in each repo.
