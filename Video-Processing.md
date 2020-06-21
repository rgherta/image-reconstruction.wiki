## FFMPEG

`apt-get install ffmpeg`

Split video in frames

`ffmpeg -i video.mp4 -r 10 frame%03d.jpg`