# 배너 소스

`banner.html`이 원본. 문구를 고친 뒤 아래 명령으로 다시 렌더링한다.

```
cd assets
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome \
  --headless --disable-gpu --hide-scrollbars \
  --force-device-scale-factor=2 --window-size=1600,340 \
  --screenshot=banner.png "file://$PWD/banner.html"
```

- 색상은 `resume.html`의 토큰과 동일 (accent `#2563EB`, ink `#111827`).
- 높이 340이 중요하다. 더 키우면 오른쪽·아래가 비어서 허전해 보인다.
- 장식 그래픽(그래프·도트 매트릭스 등)은 의도적으로 뺐다. 절제된 이력서 톤과 맞추고
  유행을 타지 않게 하기 위함이며, 도메인 관련 도식은 아는 사람이 보면 사족으로 읽힌다.
