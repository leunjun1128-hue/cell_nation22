# 최강의 세포 — GitHub Pages 업로드

## 처음 올리기

1. 이 배포용 ZIP을 내 컴퓨터에서 압축 해제합니다. 배포용 ZIP 자체를 GitHub에 올리는 것이 아닙니다.
2. GitHub에 공개 저장소를 만들고 기본 브랜치를 main 또는 master로 사용합니다.
3. 저장소 최상위에 cell.zip을 업로드합니다. cell.zip은 압축을 풀지 않습니다.
4. 저장소에서 Add file → Create new file을 누르고 파일 이름에 `.github/workflows/deploy.yml`을 입력합니다. 동봉된 같은 이름의 파일 내용을 붙여넣고 커밋합니다. 이미 폴더를 Git으로 올렸다면 이 단계는 필요 없습니다.
5. Settings → Pages → Build and deployment → Source를 GitHub Actions로 선택합니다.
6. Actions → Publish Cell Game → Run workflow를 실행합니다. 기본 브랜치를 선택하세요. 완료되면 Settings → Pages의 사이트 링크에서 게임을 실행합니다.

폴더 구조:
```text
cell.zip
.github/
  workflows/
    deploy.yml
```

macOS Finder에서는 .github 폴더가 숨겨질 수 있습니다. Command+Shift+.으로 표시할 수 있습니다. 웹 업로드 시에는 4번 방법으로 정확한 경로에 파일을 만드는 것이 확실합니다. deploy.yml을 저장소 최상위에 올리면 작동하지 않습니다.

## 게임 업데이트

저장소 최상위의 cell.zip만 새 파일로 교체하고 커밋하면 자동으로 다시 배포합니다. ZIP 내부 구조는 현재와 같이 cell/game1.html, cell/game1.js, cell/game1.wasm, cell/game1.pck 및 나머지 리소스를 유지해야 합니다.

## 동작 방식

GitHub Actions 서버에서 cell.zip을 풀고 cell 폴더의 내용을 배포합니다. game1.html을 index.html로도 복사하여 사이트 주소만 열면 게임이 시작됩니다. 큰 WASM 파일을 저장소에 직접 업로드하거나 사용자가 수동으로 합칠 필요가 없습니다.

cell.zip은 16,338,757바이트로 20MB 미만입니다. 원본 게임 파일은 변경하지 않았습니다. 제공된 HTML에서 스레드 사용은 비활성화되어 있습니다. 로컬에서 압축 무결성 및 배포 파일 구성을 확인했으며 실제 GitHub 배포와 브라우저 게임 실행은 저장소에서 확인해야 합니다.

실행 실패 시 Actions에서 실패한 단계를 확인하세요. Pages 설정 후 처음 실행이 실패했다면 Run workflow로 다시 실행하세요. 저장소 정책상 Actions 또는 Pages가 제한되어 있으면 해당 설정을 허용해야 합니다.

공식 안내: https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages
