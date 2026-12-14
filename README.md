# Nuguri · 터미널 사다리 게임

사다리를 오르고 발판을 뛰어넘으며 코인을 모으는 C 콘솔 게임입니다. 텍스트 파일(`map.txt`)에 적은 벽·사다리·코인·적 배치를 읽어 매 프레임 이동과 충돌을 계산하고, 같은 터미널 화면을 다시 그립니다.

<img src="docs/demo/walkthrough.gif" width="700" alt="터미널에서 실행한 Nuguri 타이틀, 이동과 점프, 스테이지 화면">

[시연 영상 재생 · MP4](https://cdn.jsdelivr.net/gh/unknownamed/nuguri@9b82ef74622e4f2877abb9e889499c85de112ac4/docs/demo/walkthrough.mp4)

WSL Ubuntu에서 빌드한 뒤 오른쪽으로 두 칸 이동하고 스페이스로 점프하면 아래 화면이 됩니다. 점프하며 지난 자리의 코인이 사라지고 점수가 20점 올랐습니다.

```text
Heart:♥ ♥ ♥
Stage: 1 | Score: 20
조작: ← → (이동), ↑ ↓ (사다리), Space (점프), q (종료)
########################################
#                                      #
#                                      #
#    #####      C      ###########     #
#                                      #
# C       C                     X      #
# ####  ####  #######  ############    #
#    H  #  H  #     #  # H      H #    #
#X   H  #  H  #   X #  # H      H #    #
#    H  #  H  #     # X# H      H #  C #
# ######   ############# H      H #    #
#                      # H      H #    #
#                      ############    #
#     C    ####                        #
#         #   H#    #  X     C         #
#        #     #    ################## #
#       #     C#    #             #    #
#  P      #E   #  X #             # X  #
########################################
```

`C` · `GCC`

| 항목 | 내용 |
| --- | --- |
| 기간 | 2025년 11월 ~ 12월 |
| 형태 | 수업 팀 과제 4명 (10조) |
| 맡은 부분 | 점프·충돌 판정 수정, Windows 화면 출력 속도 개선 |

## 주요 기능

- 맵 파일을 읽어 스테이지 수와 크기를 정하고 메모리를 할당합니다.
- 생명력(♥) 3개, 타이틀·게임 오버·엔딩 화면이 있습니다.
- 한 번 먹은 코인은 다시 나오지 않고, 코인 하나는 20점입니다.
- 효과음을 내며 Windows와 Linux/macOS에서 모두 컴파일됩니다.

## 내가 한 일

점프와 충돌 판정을 고치고 Windows에서의 화면 지연을 줄였습니다. 아래 링크는 원본 팀 저장소의 커밋입니다.

| 수정 | 커밋 |
| --- | --- |
| 점프 로직 버그 수정 | [1c922d5](https://github.com/Gongdang0314/nuguri/commit/1c922d5) |
| 사다리 꼭대기까지 오르기, 발밑 사다리 타고 내려가기 | [3584869](https://github.com/Gongdang0314/nuguri/commit/3584869) |
| 수평·수직 검사 순서를 바꿔 점프 중 벽을 통과하던 문제 해결 | [07381be](https://github.com/Gongdang0314/nuguri/commit/07381be) |
| 화면 깜빡임, 생명력 표시가 갱신되지 않던 문제 해결 | [d761ebc](https://github.com/Gongdang0314/nuguri/commit/d761ebc) · [7ad1c08](https://github.com/Gongdang0314/nuguri/commit/7ad1c08) |
| Windows에서 대기 시간을 타이머 객체로 바꾸고 화면 출력을 `printf` 한 번으로 줄임. 두 칸 점프 때 코인·적을 놓치던 문제도 수정 | [2d8d2cf](https://github.com/Gongdang0314/nuguri/commit/2d8d2cf) |
| 코인을 먹을 때 점프가 막히고 같은 코인이 계속 먹히던 오류 수정 | [b5d1400](https://github.com/Gongdang0314/nuguri/commit/b5d1400) |
| 내려오는 중에도 코인과 적 충돌을 검사하도록 수정 | [fc4a3ac](https://github.com/Gongdang0314/nuguri/commit/fc4a3ac) |

점프 속도에 따라 한 번의 갱신에서 세로로 여러 칸을 움직일 수 있어서, 도착한 칸만 보면 중간에 지나친 코인이 빠집니다. 그래서 `nuguri.c`의 점프 처리는 올라갈 때 `player_y - i`, 내려올 때 `player_y + i`를 따라 지나는 칸을 모두 검사합니다.

## 실행 방법

저장소 루트에서 컴파일하고 실행합니다. `map.txt`를 현재 폴더에서 읽습니다. 이동은 방향키 또는 `a`·`d`, 점프는 스페이스, 종료는 `q`입니다. WSL Ubuntu(GCC 15.2)에서 이 명령으로 빌드와 실행을 확인했습니다.

```sh
gcc nuguri.c -o nuguri
./nuguri
```

## 구조

```text
nuguri/
├── nuguri.c      게임 루프, 이동·점프·충돌, 화면 출력, 효과음
├── map.txt       스테이지별 맵 (# 벽, H 사다리, C 코인, X 적, S 시작, E 도착)
└── docs/demo/    시연 영상과 GIF
```

## 참고

- 원본 팀 저장소: [Gongdang0314/nuguri](https://github.com/Gongdang0314/nuguri)
- 팀이 작성한 원래 README(OS 호환성 문제와 해결 과정): [보기](https://github.com/unknownamed/nuguri/blob/2cde02e4d02468daaea1cc82e9a6d3bab21e3f1a/README.md)
