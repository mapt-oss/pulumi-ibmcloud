FROM jetpackio/devbox:latest@sha256:0ce877daf8f83ce37163e94bae7a12af0a6eaf3e660117c696703a2fa9cece89

# Installing your devbox project
WORKDIR /code
COPY devbox.json devbox.json
COPY devbox.lock devbox.lock
RUN sudo chown -R "${DEVBOX_USER}:${DEVBOX_USER}" /code


RUN devbox run -- echo "Installed Packages."

RUN devbox shellenv --init-hook >> ~/.profile
