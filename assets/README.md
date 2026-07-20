# 배너 소스

`banner.html`이 원본. 수정 후 아래로 다시 렌더링한다.

```
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --headless --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 --window-size=1600,500 \
  --virtual-time-budget=2500 \
  --screenshot=banner.png banner.html
```

색상은 `resume.html`의 토큰과 동일하다 (accent `#2563EB`, ink `#111827`).
우측 그래프는 qPCR 증폭 곡선이자 시그모이드 — Ct 임계선과 사이클 눈금이
성장 그래프가 아니라 qPCR 리드아웃으로 읽히게 하는 요소이므로 지우지 말 것.
