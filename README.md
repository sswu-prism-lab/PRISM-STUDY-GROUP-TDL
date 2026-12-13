# 위상적 딥러닝: PRISM 스터디 교재

**그래프를 넘어 고차원의 세계로**

성신여자대학교 AI융합학부 패턴 인식 및 지능형 시스템 모델링 연구실(PRISM Lab) 스터디 그룹이 함께 읽는 교재의 LaTeX 원고입니다. 그래프 딥러닝의 기초에서 출발해, 단체 복합체(simplicial complex) 같은 고차 구조 위에서 동작하는 위상적 딥러닝(Topological Deep Learning)까지 다룹니다.

- 저자: 고원준
- 라이선스: [CC BY-NC-ND 2.0 KR](#라이선스)
- 상태: 작성 중 (서문과 1장, 7장, 8장에 본문이 있고, 2~6장은 절 구성만 잡혀 있습니다)

## 스터디 목적

이 교재는 연구실 구성원이 위상적 딥러닝을 처음부터 따라올 수 있도록 만든 학습 자료입니다.

현실의 많은 데이터는 둘 사이의 관계만으로는 설명되지 않습니다. 퇴행성 뇌질환 진단에 쓰이는 뇌 영역들 사이의 상호작용, 단백질의 3차원 구조, 여러 사람이 함께하는 협업처럼 셋 이상이 동시에 얽힌 관계가 있습니다. 그래프는 이런 고차 상호작용을 담기 어렵고, 위상적 딥러닝은 이를 단체 복합체나 셀 복합체 같은 구조로 표현해 학습합니다.

스터디는 다음을 목표로 합니다.

- 그래프 이론과 선형대수, 스펙트럼 이론의 기초를 다진다.
- 그래프 뉴럴 네트워크와 메시지 패싱의 원리와 한계를 이해한다.
- 위상수학의 기초 개념을 익히고, 이를 고차 구조 위의 딥러닝으로 확장한다.
- 예제 코드로 개념을 직접 확인한다.

구성원 대부분이 수학 전공자가 아니므로, 엄밀한 증명보다 직관과 응용을 앞세워 설명합니다. 빠르게 바뀌는 분야라서 내용은 계속 고쳐 나갑니다.

## 대상과 선수 지식

- 학부 수준의 선형대수, 확률, 통계
- 프로그래밍 경험 (Python)
- 경사하강법 같은 머신러닝·딥러닝 기초를 알면 도움이 됩니다.

예제 코드는 [PyTorch Geometric](https://pytorch-geometric.readthedocs.io/)과 [TopoNetX](https://pyt-team.github.io/toponetx)를 사용합니다. 개념을 이해하기 위한 교육용 코드이며, 실제 서비스용 구현을 목표로 하지는 않습니다.

## 진행 일정

> [!WARNING]
> **TODO: 일정 미정.** 스터디 기간, 모임 방식, 주차별 범위가 정해지면 아래 표를 채워 주세요.

- 기간: `TODO (예: 2027년 3월 ~ 6월)`
- 모임: `TODO (요일, 시간, 장소 또는 온라인)`
- 진행 방식: `TODO (예: 주차별 발표자가 해당 장을 정리해 발표하고 토론)`

| 주차 | 날짜 | 범위 | 발표자 | 비고 |
|:---:|:---:|---|---|---|
| 1 | `TODO` | 서문, 1장 서론 | `TODO` | |
| 2 | `TODO` | 2장 선형대수 및 스펙트럼 이론 | `TODO` | |
| 3 | `TODO` | 3장 그래프 이론 | `TODO` | |
| 4 | `TODO` | 4장 그래프 뉴럴 네트워크 | `TODO` | |
| 5 | `TODO` | 5장 메시지 패싱 뉴럴 네트워크 | `TODO` | |
| 6 | `TODO` | 6장 그래프 모델의 한계 | `TODO` | |
| 7 | `TODO` | 7장 집합 이론과 대수적 구조 | `TODO` | |
| 8 | `TODO` | 8장 위상 공간과 다양체 | `TODO` | |
| … | `TODO` | (보강되는 장) | `TODO` | |

## 교재 구성

현재 `main.tex` 기준입니다. 목차는 보강 중이라 바뀔 수 있습니다.

- 서문
- 1장 서론
- **1부 선형대수 및 그래프 기초 이론**
  - 2장 선형대수 및 스펙트럼 이론
  - 3장 그래프 이론
- **2부 그래프 딥러닝**
  - 4장 그래프 뉴럴 네트워크
  - 5장 메시지 패싱 뉴럴 네트워크
  - 6장 그래프 모델의 한계
- **3부 위상수학 기초 이론**
  - 7장 집합 이론과 대수적 구조
  - 8장 위상 공간과 다양체
- 부록: 다항식

## 리포지토리 구조

```
.
├── main.tex            # 교재 본체 (표지, 일러두기, 장 구성, 용어 및 표기법)
├── main.bib            # 참고문헌 (biblatex)
├── chapters/           # 장별 원고 (CH00_preface.tex ~ CH08_topology.tex, appendix.tex)
│                       #   CH99_tmp.tex는 임시 저장용 장으로, main.tex에서 주석 처리되어 있음
├── images/             # 표지(cover.pdf, cover_black.pdf)와 장별 그림(CH01_*, CH07_*, CH08_*)
├── kaobook.cls         # kaobook 문서 클래스와 부속 파일
├── kao.sty
├── kaobiblio.sty
├── kaorefs.sty
├── kaotheorems.sty
└── kaohandt.cls
```

kaobook 클래스 파일이 리포에 들어 있으므로 따로 설치할 필요가 없습니다. 빌드 결과물(`main.pdf`, `*.aux`, `*.log` 등)은 커밋하지 않습니다. 완성본 PDF 배포 위치: `TODO (예: GitHub Releases)`

## 빌드 방법

이 교재는 [kaobook](https://github.com/fmarotta/kaobook) 클래스를 바탕으로 pdfLaTeX과 ko.TeX(kotex)로 조판합니다. 참고문헌은 biblatex와 Biber, 색인은 makeindex로 만듭니다.

### 필요한 것

- TeX 배포판: TeX Live 2022 이상 또는 MiKTeX
  - 패키지가 많이 쓰이므로 TeX Live는 전체 설치(scheme-full)를 권장합니다.
  - 한글: `kotex`, 나눔 글꼴 Type1 판(`nanumtype1`) (TeX Live의 `collection-langkorean`에 포함)
  - 그 밖에 `biblatex`, `tikz`, `lettrine`, `newpx`, TeX Gyre 글꼴, `tcolorbox`, `algorithm2e`, `todonotes` 등
- Biber (biblatex 백엔드)
- makeindex (TeX 배포판에 포함)

Ubuntu에서 전체 설치 대신 필요한 묶음만 받는다면 다음을 참고하세요.

```bash
sudo apt install texlive-latex-extra texlive-fonts-extra texlive-science \
  texlive-bibtex-extra texlive-lang-korean tex-gyre biber latexmk
```

### 명령줄에서

Ubuntu 24.04의 TeX Live 2023에서 아래 순서로 빌드하면 오류 없이 PDF가 만들어집니다.

```bash
pdflatex main
biber main
makeindex main
pdflatex main
pdflatex main
```

또는 latexmk를 쓰면 Biber와 makeindex까지 필요한 만큼 알아서 반복합니다.

```bash
latexmk -pdf main
```

- 색인은 `imakeidx`가 컴파일 중에 makeindex를 직접 부르기도 합니다. 색인이 비어 있으면 `makeindex main`을 한 번 실행한 뒤 다시 컴파일하세요.
- 용어집(glossaries)과 기호표(nomencl)는 쓰지 않으므로 `makeglossaries`는 필요 없습니다.
- 정리할 때는 `latexmk -c`로 중간 파일을 지울 수 있습니다.

### TeXstudio에서 (Windows)

1. `Options > Configure TeXstudio > Build`에서 Default Compiler를 **PdfLaTeX**, Default Bibliography Tool을 **Biber**로 둡니다.
2. `main.tex`를 열고 **Build & View**(F5)를 누릅니다.
3. 참고문헌이 비어 있으면 `Tools > Bibliography`(F8)를 한 번 실행하고, 색인이 비어 있으면 `Tools > Index`를 실행한 뒤 다시 빌드합니다.

MiKTeX를 쓰면 없는 패키지는 처음 컴파일할 때 설치하라는 창이 뜹니다.

## 기여와 오탈자 제보

오탈자나 잘못된 설명을 발견하면 이 리포의 Issues에 남겨 주세요.

## 라이선스

교재 본문은 [크리에이티브 커먼즈 저작자표시-비영리-변경금지 2.0 대한민국 라이선스(CC BY-NC-ND 2.0 KR)](https://creativecommons.org/licenses/by-nc-nd/2.0/kr/)를 따릅니다.

kaobook 클래스 파일(`kaobook.cls`, `kao*.sty`, `kaohandt.cls`)은 원저작자의 LaTeX Project Public License(LPPL)를 따릅니다.
