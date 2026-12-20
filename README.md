# 🌿 숲속의 연금술사 (The Forest Alchemist)

![Preview](./assets/preview.jpg)

중세 마을 옆 원시림 오두막에서 약초·버섯을 재배하고, 돌절구와 가마솥으로 물약을 조제해 마을에 처방·판매하는 1인칭 3D 웹 게임입니다.
**8종의 실사 PBR 텍스처**가 `index.html`에 기본 내장되어 있어 별도 설정 없이 바로 실행됩니다.

## 🚀 GitHub Pages (`github.io`) 배포 방법

### 방법 1: 브랜치 정적 배포 (가장 간단)
1. 이 압축 파일의 모든 내용(`index.html`, `.nojekyll`, `_config.yml`, `404.html`, `assets/`, `.github/`)을 GitHub 저장소 루트에 업로드합니다.
2. 저장소 상단 **Settings → Pages → Build and deployment**로 이동합니다.
3. **Source**를 **Deploy from a branch**, **Branch**를 `main` / `/ (root)`로 선택하고 **Save**를 누릅니다.
4. 약 1분 뒤 `https://<아이디>.github.io/<저장소명>/`에서 바로 플레이할 수 있습니다.

### 방법 2: GitHub Actions 자동 배포
- **Settings → Pages → Source**를 **GitHub Actions**로 바꾸면 `.github/workflows/deploy-pages.yml`이 자동으로 정적 호스팅을 배포합니다.

## 🎮 조작법
- `WASD` 이동 / `Shift` 달리기 / `Space` 점프
- `E` 상호작용 (심기, 물주기, 수확, 돌절구, 가마솥, 마을 상점·처방)
- `1~9` 핫바 선택 / `G` 연금술 도감 / `T` 실사 PBR 텍스처 스튜디오 / `N` 시간대 전환
