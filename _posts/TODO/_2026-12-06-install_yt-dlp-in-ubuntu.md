sudo apt remove -y yt-dlp
sudo apt install -y ffmpeg curl
sudo curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp
sudo chmod a+rx /usr/local/bin/yt-dlp
yt-dlp --version

## Download a video
yt-dlp -f "bv*+ba/b" --merge-output-format mp4 "https://youtu.be/mCq8-xTH7jA"

## Download the subtitles
yt-dlp --skip-download --write-subs --write-auto-subs --sub-langs "en.*" --convert-subs srt https://www.youtube.com/watch?v=mCq8-xTH7jA
