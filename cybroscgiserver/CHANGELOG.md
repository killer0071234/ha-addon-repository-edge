# Changelog since v0.4.0
- Merge pull request #40 from killer0071234/fix/base-image-21.1.0

Fix CI build: update base image to 21.1.0 
- Update base image to 21.1.0

The 21.0.7 base pins musl=1.2.6-r2 in /etc/apk/world, while the Alpine
repository now ships musl-dev 1.2.6-r3, so 'apk add build-base' fails
with 'unable to select packages'. 21.1.0 pins musl 1.2.6-r3.

Claude-Session: https://claude.ai/code/session_014aMqxthjudLEvneLvEuKx4 
