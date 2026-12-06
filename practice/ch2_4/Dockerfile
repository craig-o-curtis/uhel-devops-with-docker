
FROM ubuntu:24.04

WORKDIR /mydir

# Installs - curl, yt-dlp, ffmpeg, and python3-pip
RUN apt-get update && apt-get install -y curl ffmpeg python3
# -L is for following redirects, -o is for output file
RUN curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp

# a+rx is for all users to have read and execute permissions
RUN chmod a+rx /usr/local/bin/yt-dlp

# but need to accept arg, so use ENTRYPOINT instead of CMD
ENTRYPOINT ["/usr/local/bin/yt-dlp"]

# define a default argument
CMD ["https://www.youtube.com/watch?v=Aa55RKWZxxI"]