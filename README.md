# Nuguri · 터미널에서 달리는 너구리

플레이어가 사다리를 타고 발판을 뛰어넘으며 코인을 모으는 C 콘솔 게임입니다. 텍스트 맵에 벽·사다리·코인·적의 위치가 들어 있고, 매 프레임 이동과 충돌을 계산해 같은 터미널 화면을 다시 그립니다.

적과 부딪히면 생명력이 줄고, 코인을 모으며 다음 스테이지에 도전합니다. 고급자료구조 10조에서 황대겸은 점프하거나 내려올 때 코인과 적을 놓치던 판정, Windows 터미널에서 화면을 출력하는 속도를 개선했습니다.

<a href="https://cdn.jsdelivr.net/gh/unknownamed/nuguri@9b82ef74622e4f2877abb9e889499c85de112ac4/docs/demo/walkthrough.mp4"><img src="docs/demo/walkthrough.gif" width="700" alt="Ubuntu에서 직접 빌드하고 조작한 터미널 · 타이틀, 이동과 점프, 스테이지 화면"></a>

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/nuguri@9b82ef74622e4f2877abb9e889499c85de112ac4/docs/demo/walkthrough.mp4) · Ubuntu에서 직접 빌드하고 조작한 터미널 · 타이틀, 이동과 점프, 스테이지 화면

## 점프할 때 생기던 두 가지 문제

- **코인을 먹고 점프가 막혔습니다.** 같은 코인이 계속 수집되던 경우와 점프 입력을 함께 수정했습니다. [수정 커밋](https://github.com/Gongdang0314/nuguri/commit/b5d14002)
- **내려올 때는 충돌이 빠졌습니다.** 상승할 때처럼 하강 중에도 코인과 적을 검사하도록 바꿨습니다. [수정 커밋](https://github.com/Gongdang0314/nuguri/commit/fc4a3acd)

Windows에서는 한 화면을 그릴 때 출력 호출을 줄이고 타이머로 대기 시간을 처리했습니다. [출력 변경 내역](https://github.com/Gongdang0314/nuguri/commit/2d8d2cf0)

[게임 코드](nuguri.c) · [스테이지 맵](map.txt)

## 실행

Ubuntu와 Windows의 WSL에서 GCC를 사용할 수 있습니다. 맵 파일을 읽을 수 있도록 저장소 루트에서 실행합니다. A·D로 좌우로 이동하고 스페이스로 점프합니다.

```sh
gcc nuguri.c -o nuguri
./nuguri
```

[팀 원본 저장소](https://github.com/Gongdang0314/nuguri) · [기존 팀 README](https://github.com/unknownamed/nuguri/blob/2cde02e4d02468daaea1cc82e9a6d3bab21e3f1a/README.md)
