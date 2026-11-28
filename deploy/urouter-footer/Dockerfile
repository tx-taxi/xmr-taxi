# Footer assets only. The root Dockerfile remains the normal full build.
FROM gahlk1fnydcchwlbsitqzqow:cfec413da10799073cff090e1332e99ef094d2b5
USER root
COPY frontend/src/resources/urouter-footer.js /usr/share/nginx/html/browser/resources/urouter-footer.js
COPY frontend/src/resources/urouter/ /usr/share/nginx/html/browser/resources/urouter/
COPY deploy/urouter-footer/patch.cjs /tmp/patch-urouter-footer.cjs
RUN node /tmp/patch-urouter-footer.cjs /usr/share/nginx/html/browser xmr 22a4362d9760c10e && rm /tmp/patch-urouter-footer.cjs
USER root
