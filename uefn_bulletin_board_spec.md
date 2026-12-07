# UEFN Bulletin Board System Specification & Implementation

## 1. Project Overview & Goal
- **Platform:** Unreal Editor for Fortnite (UEFN) / Verse
- **Objective:** 멀티플랫폼(PC, 콘솔 게임패드, 모바일) 환경에서 가독성과 조작 편의성이 확보된 2D 모달 탭 기반 인게임 게시판 시스템 구현
- **Architecture:** 3D 월드 텍스트 가독성 저하를 방지하기 위해 **3D 트리거(`button_device`) + 2D 모달 UI(`player_ui` / `canvas`)** 하이브리드 구조를 채택한다.

---

## 2. Core Technical & UX Constraints (필수 준수 사항)
1. **Input Mode 전환 필수:** UI 오픈 시 반드시 `ui_input_mode.All`을 적용하고, 닫기 버튼 클릭 시 `RemoveWidget`을 호출하여 게임 플레이 조작으로 즉시 복귀시킨다. (콘솔 패드 유저가 UI에 갇히는 현상 방지)
2. **가독성 및 안전 영역(Safe Zone):** 1080p 기준 화면 외곽 15% 여백을 두어 중앙 70% 영역(`Anchors: 0.15 ~ 0.85`) 내에 배치한다.
3. **데이터 분리:** 게시글 데이터(카테고리, 제목, 날짜/뱃지, 본문)는 `board_post` 구조체(`struct`) 배열로 분리하여 추후 텍스트 수정 및 확장이 용이하게 유지한다.
4. **순수 Verse UI 구현:** 별도 UMG 에셋 의존성 없이 `/UnrealEngine.com/Temporary/UI` 및 `/Fortnite.com/UI` 모듈만으로 즉시 컴파일 및 테스트 가능하도록 작성한다.

---

## 3. Agent Execution Rules (에이전트 작업 규칙)
1. **Plan First:** 코드를 수정하거나 확장하기 전, 현재 프로젝트의 기존 `.verse` 파일 구조와 네임스페이스 규칙을 먼저 스캔하고 설계안을 보고한 뒤 승인받고 진행한다.
2. **Editor Boundary:** UEFN 에디터 GUI 작업(디바이스 배치, `@editable` 프로퍼티 연결)은 에이전트가 직접 수행할 수 없으므로, 코드 생성 후 개발자가 UEFN 에디터에서 수행해야 할 연결 체크리스트를 반드시 함께 출력한다.

---

## 4. Reference Implementation (`bulletin_board_device.verse`)

프로젝트의 `Content` 폴더 내 적절한 경로에 아래 코드를 기반으로 `bulletin_board_device.verse` 파일을 생성한다.

```verse
using { /[Fortnite.com/Devices](https://Fortnite.com/Devices) }
using { /[Fortnite.com/UI](https://Fortnite.com/UI) }
using { /Verse.org/Simulation }
using { /Verse.org/Colors }
using { /[UnrealEngine.com/Temporary/Diagnostics](https://UnrealEngine.com/Temporary/Diagnostics) }
using { /[UnrealEngine.com/Temporary/UI](https://UnrealEngine.com/Temporary/UI) }
using { /[UnrealEngine.com/Temporary/SpatialMath](https://UnrealEngine.com/Temporary/SpatialMath) }

# 1. 게시판 게시글 데이터 구조체
board_post := struct:
    Category : string
    Title : string
    DateTag : string
    BodyLines : []string

# 2. 게시판 메인 디바이스 클래스
bulletin_board_device := class(creative_device):

    # UEFN 에디터에서 연결할 상호작용 버튼
    @editable
    OpenBoardButton : button_device = button_device{}

    # 게시글 데이터 정의 (필요에 따라 항목 추가/수정)
    BoardPosts : []board_post = array:
        board_post:
            Category := "공지사항"
            Title := "서버 오픈 및 플레이 가이드 안내"
            DateTag := "NOTICE"
            BodyLines := array:
                "• 본 맵은 최대 16인 멀티플레이를 지원합니다."
                "• 비매너 행위 및 버그 악용 시 제재될 수 있습니다."
                "• 우측 하단 닫기 버튼으로 언제든 창을 닫을 수 있습니다."
        board_post:
            Category := "패치노트"
            Title := "v1.2 업데이트 내역"
            DateTag := "NEW"
            BodyLines := array:
                "• 신규 로비 게시판 UI 시스템이 추가되었습니다."
                "• 무기 밸런스 및 이동 속도가 일부 조정되었습니다."
                "• 콘솔 패드 UI 포커스 버그가 수정되었습니다."
        board_post:
            Category := "조작법"
            Title := "기본 조작 및 단축키 안내"
            DateTag := "GUIDE"
            BodyLines := array:
                "• [상호작용 키] : 게시판 및 상점 열기"
                "• [좌측 탭 버튼] : 카테고리 전환"
                "• [닫기 버튼] : 게임 화면으로 즉시 복귀"

    # 플레이어별 현재 열린 UI 위젯 및 선택된 탭 인덱스 추적
    var PlayerWidgets : [player]?canvas = map{}
    var PlayerSelectedTab : [player]int = map{}

    # String을 Verse UI용 message로 변환하는 헬퍼
    StringToMessage<localizes>(Text : string) : message = "{Text}"

    OnBegin<override>()<suspends> : void =
        OpenBoardButton.InteractedWithEvent.Subscribe(OnOpenButtonInteracted)

    # 버튼 상호작용 시 게시판 열기
    OnOpenButtonInteracted(Agent : agent) : void =
        if (Player := player[Agent]):
            if (set PlayerSelectedTab[Player] = 0) {}
            ShowBoardUI(Player, 0)

    # 게시판 UI 생성 및 화면 출력
    ShowBoardUI(Player : player, TabIndex : int) : void =
        if (PlayerUI := GetPlayerUI[Player]):
            # 기존에 열린 UI가 있다면 먼저 제거
            RemoveBoardUI(Player)

            NewCanvas := CreateBoardCanvas(Player, TabIndex)
            PlayerUI.AddWidget(NewCanvas, player_ui_slot{InputMode := ui_input_mode.All})
            if (set PlayerWidgets[Player] = option{NewCanvas}) {}

    # 게시판 UI 제거 및 게임 조작 복귀
    RemoveBoardUI(Player : player) : void =
        if (PlayerUI := GetPlayerUI[Player]):
            if (ExistingWidget := PlayerWidgets[Player]?):
                PlayerUI.RemoveWidget(ExistingWidget)
                if (set PlayerWidgets[Player] = false) {}

    # 2D 모달 레이아웃 조립 (좌측 탭 / 우측 본문 / 하단 닫기)
    CreateBoardCanvas(Player : player, ActiveIndex : int) : canvas =
        CurrentPost := if (Post := BoardPosts[ActiveIndex]) then Post else board_post{
            Category := "안내", Title := "등록된 글이 없습니다.", DateTag := "-", BodyLines := array{}
        }

        # 좌측 카테고리 탭 버튼 리스트 생성
        var TabSlots : []stack_box_slot = array{}
        for (Idx -> Post : BoardPosts):
            TabBtn := button_loud{DefaultText := StringToMessage(Post.Category)}
            TabBtn.OnClick().Subscribe(tab_click_handler{Device := Self, TargetPlayer := Player, TabIndex := Idx}.HandleClick)
            set TabSlots += array:
                stack_box_slot:
                    Widget := TabBtn
                    Padding := margin{Bottom := 12.0}
                    HorizontalAlignment := horizontal_alignment.Fill

        LeftTabBox := stack_box:
            Orientation := orientation.Vertical
            Slots := TabSlots

        # 우측 본문 텍스트 블록 조립
        var BodySlots : []stack_box_slot = array:
            stack_box_slot:
                Widget := text_block{
                    DefaultText := StringToMessage("[{CurrentPost.DateTag}] {CurrentPost.Title}"),
                    DefaultTextColor := NamedColors.Gold
                }
                Padding := margin{Bottom := 20.0}
                HorizontalAlignment := horizontal_alignment.Left

        for (Line : CurrentPost.BodyLines):
            set BodySlots += array:
                stack_box_slot:
                    Widget := text_block{
                        DefaultText := StringToMessage(Line),
                        DefaultTextColor := NamedColors.White
                    }
                    Padding := margin{Bottom := 10.0}
                    HorizontalAlignment := horizontal_alignment.Left

        RightContentBox := stack_box:
            Orientation := orientation.Vertical
            Slots := BodySlots

        # 닫기 버튼
        CloseBtn := button_regular{DefaultText := StringToMessage("닫기 (CLOSE)")}
        CloseBtn.OnClick().Subscribe(close_click_handler{Device := Self, TargetPlayer := Player}.HandleClick)

        # 전체 레이아웃 캔버스 반환 (Safe Zone 고려 중앙 배치)
        return canvas:
            Slots := array:
                # 반투명 어두운 배경 패널
                canvas_slot:
                    Anchors := anchors{Minimum := vector2{X := 0.15, Y := 0.15}, Maximum := vector2{X := 0.85, Y := 0.85}}
                    Offsets := margin{Left := 0.0, Top := 0.0, Right := 0.0, Bottom := 0.0}
                    Widget := color_block{
                        DefaultColor := MakeColorFromSRGB(0.05, 0.07, 0.12),
                        DefaultOpacity := 0.92
                    }
                # 좌측 사이드바 (탭 영역)
                canvas_slot:
                    Anchors := anchors{Minimum := vector2{X := 0.18, Y := 0.22}, Maximum := vector2{X := 0.35, Y := 0.75}}
                    Offsets := margin{Left := 0.0, Top := 0.0, Right := 0.0, Bottom := 0.0}
                    Widget := LeftTabBox
                # 우측 콘텐츠 영역
                canvas_slot:
                    Anchors := anchors{Minimum := vector2{X := 0.38, Y := 0.22}, Maximum := vector2{X := 0.82, Y := 0.72}}
                    Offsets := margin{Left := 0.0, Top := 0.0, Right := 0.0, Bottom := 0.0}
                    Widget := RightContentBox
                # 우측 하단 닫기 버튼
                canvas_slot:
                    Anchors := anchors{Minimum := vector2{X := 0.68, Y := 0.75}, Maximum := vector2{X := 0.82, Y := 0.82}}
                    Offsets := margin{Left := 0.0, Top := 0.0, Right := 0.0, Bottom := 0.0}
                    Widget := CloseBtn

# 버튼 클릭 시 플레이어/인덱스 컨텍스트를 전달하기 위한 헬퍼 클래스들
tab_click_handler := class:
    Device : bulletin_board_device
    TargetPlayer : player
    TabIndex : int

    HandleClick(Message : widget_message) : void =
        if (set Device.PlayerSelectedTab[TargetPlayer] = TabIndex) {}
        Device.ShowBoardUI(TargetPlayer, TabIndex)

close_click_handler := class:
    Device : bulletin_board_device
    TargetPlayer : player

    HandleClick(Message : widget_message) : void =
        Device.RemoveBoardUI(TargetPlayer)