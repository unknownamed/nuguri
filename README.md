# Nuguri · 터미널에서 달리는 너구리

맵의 발판을 뛰어다니며 코인을 모으고 적을 피하는 C 콘솔 게임입니다. 고급자료구조 10조에서 황대겸은 점프 중 충돌 판정과 Windows 콘솔의 화면 출력을 개선했습니다.

<img src="https://github.com/user-attachments/assets/77b0c9ac-7f80-414b-8705-e51b6a295f6a" width="680" alt="팀이 기록한 Nuguri 스테이지 1 게임 화면">

## 점프할 때 생기던 두 가지 문제

- **코인을 먹고 점프가 막혔습니다.** 같은 코인이 계속 수집되던 경우와 점프 입력을 함께 수정했습니다. [수정 커밋](https://github.com/Gongdang0314/nuguri/commit/b5d14002)
- **내려올 때는 충돌이 빠졌습니다.** 상승할 때처럼 하강 중에도 코인과 적을 검사하도록 바꿨습니다. [수정 커밋](https://github.com/Gongdang0314/nuguri/commit/fc4a3acd)

Windows에서는 한 화면을 그릴 때 출력 호출을 줄이고 타이머로 대기 시간을 처리했습니다. [출력 변경 내역](https://github.com/Gongdang0314/nuguri/commit/2d8d2cf0)

[게임 코드](nuguri.c) · [스테이지 맵](map.txt)

```sh
gcc nuguri.c -o nuguri
./nuguri
```

[팀 원본 저장소](https://github.com/Gongdang0314/nuguri) · [기존 팀 README](https://github.com/unknownamed/nuguri/blob/2cde02e4d02468daaea1cc82e9a6d3bab21e3f1a/README.md)
