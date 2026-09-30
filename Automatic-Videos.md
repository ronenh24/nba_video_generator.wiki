# Make Videos With Agent - **NEW**
Makes videos of the LLM determined best player performances of specified date.

```python
from nba_video_generator.run_agent import nba_agent

date = "2025-12-25"

ffmpeg_path = r"C:\Users\ronen\Documents\Projects\nba_video_generator\src\nba_video_generator\ffmpeg-2025-10-21-git-535d4047d3-essentials_build\bin\ffmpeg.exe"

threshold = True

approve = False

nba_agent(date, ffmpeg_path, threshold, approve)
```

## Parameters
- threshold (default True): Players who meet thresholds in [src/nba_video_generator/nba_agent/config.py](src/nba_video_generator/nba_agent/config.py) are considered for videos.
- approve (default False): Choice to make a video of chosen player from agent.

