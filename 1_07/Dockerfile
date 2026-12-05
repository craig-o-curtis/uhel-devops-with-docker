# Start from the ubuntu:24.04 image
FROM ubuntu:24.04

# Use /usr/src/app/ as workdir
WORKDIR /usr/src/app

# Copy script.sh file from this location to /usr/src/app/ creating /usr/src/app/script.sh.
COPY script.sh .

# Execute a command with `/bin/sh -c` prefix.
RUN apt-get update && apt-get install -y curl && curl --version

# When running Docker run the command
CMD ["./script.sh"]