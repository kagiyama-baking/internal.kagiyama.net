# irodori-cpu（CPU だけで動く Irodori-TTS のランタイム）のイメージ
#
# 公式のイメージが無いので、VM 上でソースからビルドする。
# 版はタグと commit の両方で固定し、clone した commit がタグの指す先と違えばビルドを止める。
# ベースは上流の CI（ubuntu-22.04、GCC 11）と揃える。glibc 2.34 以上が要るため Alpine は使えない。
# irodori-cpu の版と commit は defaults/main.yml から compose の build.args で渡す（ここに既定値は置かない）。
# ベースイメージはダイジェストまで固定する。build と実行の 2 か所は同じ値に揃えること。

FROM ubuntu:22.04@sha256:f8094bc50f643efc04935a4bc01e4050c7e117cfaefc6653c8215aa876f7762f AS build
ARG IRODORI_VERSION
ARG IRODORI_COMMIT
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates git cmake g++ make \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /src
RUN test -n "${IRODORI_VERSION}" && test -n "${IRODORI_COMMIT}" \
    && git clone --depth 1 --branch "v${IRODORI_VERSION}" https://github.com/nyosegawa/irodori-cpu.git . \
    && test "$(git rev-parse HEAD)" = "${IRODORI_COMMIT}"
RUN cmake -B build -DCMAKE_BUILD_TYPE=Release \
    && cmake --build build -j"$(nproc)" --target irodori-cpu \
    && test "$(./build/irodori-cpu --version)" = "irodori-cpu ${IRODORI_VERSION}"

FROM ubuntu:22.04@sha256:f8094bc50f643efc04935a4bc01e4050c7e117cfaefc6653c8215aa876f7762f
# curl: モデルの取得（irodori-cpu はシステムの curl で Hugging Face から取得する）と healthcheck に使う
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl \
    && rm -rf /var/lib/apt/lists/*
COPY --from=build /src/build/irodori-cpu /usr/local/bin/irodori-cpu
ENV SPEECH_MODEL_DIR=/models
ENTRYPOINT ["irodori-cpu"]
