# UEFN 인게임 게시판 시스템 구현 명세서 (Verse + UI)

## 1. 작업 개요 및 목적
* **대상 환경:** Unreal Editor for Fortnite (UEFN) / Verse
* **목표:** 3D 월드 텍스트의 가독성 저하를 방지하고 멀티플랫폼(PC, 콘솔 게임패드, 모바일)을 지원하는 **3D 트리거 + 2D 모달/탭 기반 게시판 시스템** 구현
* **핵심 요구사항:**
  * `button_device` 상호작용 시 해당 플레이어(`agent`)에게만 2D 모달 UI 출력
  * 콘솔 게임패드 유저가 UI에 갇히지 않도록 `ui_input_mode.All` 적용 및 명확한 닫기 복귀 처리
  * 게시글 데이터(`struct`)와 UI 렌더링 로직 분리

---

## 2. 에이전트 실행 규칙 (Claude Code 지침)
1. **프로젝트 구조 선확인:** 파일을 생성하기 전, 현재 프로젝트 디렉토리의 기존 `.verse` 파일 경로 및 네임스페이스 규칙을 먼저 스캔하여 충돌을 방지할 것.
2. **작업 범위 준수:** 에이전트는 `.verse` 스크립트 파일 생성 및 수정만 수행하며, UEFN 에디터 GUI 작업(디바이스 배치, `@editable` 프로퍼티 연결)은 아래 체크리스트를 통해 개발자에게 안내할 것.
3. **API 호환성:** `/Fortnite.com/Devices`, `/Fortnite.com/UI`, `/UnrealEngine.com/Temporary/UI` 표준 모듈만 사용하고 구버전(deprecated) API 사용을 금지할 것.

---

## 3. 구현 코드 (`bulletin_board_device.verse`)

프로젝트의 `Content` 경로(기존 `.verse` 파일들과 동일한 위치)에 아래 파일을 생성하십시오.

```verse
using { /Fortnite.com/Devices }
using { /Fortnite.com/UI }
using { /Verse.org/Simulation }
using { /Verse.org/Colors }
using { /UnrealEngine.com/Temporary/Diagnostics }
using { /UnrealEngine.com/Temporary/UI }
using { /UnrealEngine.com/Temporary/SpatialMath }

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

    # 2D 모달 레이아웃 조립 (좌측 탭 25% / 우측 본문 60% / 하단 닫기)
    CreateBoardCanvas(Player : player, ActiveIndex : int) : canvas =
        # 현재 선택된 게시글 가져오기 (인덱스 범위 안전 처리)
        CurrentPost := if (Post := BoardPosts[ActiveIndex]) then Post else board_post{
            Category := "안내", Title := "등록된 글이 없습니다.", DateTag := "-", BodyLines := array{}
        }

        # 좌측 카테고리 탭 버튼 리스트 생성
        var TabSlots : []stack_box_slot = array{}
        for (Idx -> Post : BoardPosts):
            TabBtn := button_loud{DefaultText := StringToMessage(Post.Category)}
            # 클릭 이벤트에 탭 인덱스 바인딩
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
```

---

## 4. UEFN 에디터 수동 연결 체크리스트 (개발자 수행)
1. **Verse 빌드:** 상단 메뉴 `Verse` → `Build Verse Code` 실행 후 컴파일 에러가 없는지 확인.
2. **디바이스 배치:**
   * 콘텐츠 브라우저의 `CreativeDevices` 폴더에서 `bulletin_board_device`를 월드(로비)에 배치.
   * 로비 게시판 오브젝트 앞에 상호작용용 `Button Device`를 배치하고 `Interaction Text`를 `"게시판 열기"`로 설정.
3. **프로퍼티 바인딩:**
   * 배치한 `bulletin_board_device`를 선택 → 디테일(Details) 패널의 `OpenBoardButton` 필드에 위 `Button Device`를 할당.

---

## 5. 향후 확장 포인트 (필요 시 추가 지시)
* **유저 글쓰기 기능:** `editable_text_box` 위젯과 `OnTextCommitted` 이벤트를 추가하여 인게임 유저 방명록/제보 기능 확장 가능.
* **동적 랭킹 연동:** `BoardPosts`의 특정 탭 선택 시 플레이어 통계(`player_stats` 또는 커스텀 스코어 맵)를 조회해 실시간 순위 리스트를 렌더링하도록 분기 처리 가능.