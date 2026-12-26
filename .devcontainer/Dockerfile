FROM mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm

# 記事画像の変換・リサイズ用 (例: convert in.jpg -resize 1600x -quality 80 out.webp)
RUN apt-get update \
	&& export DEBIAN_FRONTEND=noninteractive \
	&& apt-get install -y --no-install-recommends imagemagick webp \
	&& apt-get clean \
	&& rm -rf /var/lib/apt/lists/*

# Claude Code の設定用ボリュームが node 所有で作られるよう、マウント先を先に用意する
RUN install -d -o node -g node /home/node/.claude

# Claude Code CLI。自動更新できるよう、root ではなく node ユーザーで入れる
USER node
RUN umask 0002 \
	&& npm install -g @anthropic-ai/claude-code \
	&& claude --version
USER root
