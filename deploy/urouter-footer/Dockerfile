# Footer assets only. The root Dockerfile remains the normal full build.
FROM gahlk1fnydcchwlbsitqzqow:e4e69c913d6c44069bc1679226bafd63d62e4e20
USER root
COPY frontend/src/resources/urouter-footer.js /usr/share/nginx/html/browser/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /usr/share/nginx/html/browser/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /usr/share/nginx/html/browser xmr d8c9b510f63b27b7 && rm /tmp/patch-urouter-footer.cjs
USER root
