# SweetChan

Shift를 누른 채 파일을 끌면 커서 둘레에 원형 메뉴가 뜨고, 원하는 칸에 놓으면 그 형식으로 바꿔 주는 프로그램입니다.
바뀐 파일은 원본 옆에 새로 생기고, 원본은 그대로 남습니다. 모든 변환은 내 컴퓨터 안에서 끝나며 파일을 어디로도 보내지 않습니다.

<table>
  <tr>
    <td align="center" width="33%"><img src="images/ring-open.png" width="240" alt="파일을 끌면 커서 둘레에 원형 메뉴가 뜬 모습"></td>
    <td align="center" width="33%"><img src="images/ring-pick.png" width="240" alt="한글 칸 위에 올려 바뀔 파일 이름이 보이는 모습"></td>
    <td align="center" width="33%"><img src="images/ring-done.png" width="240" alt="놓은 뒤 원본 옆에 만들었다고 알려 주는 모습"></td>
  </tr>
  <tr>
    <td align="center">① Shift를 누른 채 끌면<br>메뉴가 뜹니다</td>
    <td align="center">② 칸 위에 올리면<br>바뀔 파일 이름이 보입니다</td>
    <td align="center">③ 놓으면 원본 옆에<br>새 파일이 생깁니다</td>
  </tr>
</table>

## 내려받기

| 운영체제 | 파일 |
|---|---|
| 윈도우 10·11 (64비트) | [installSweetChan.exe](https://github.com/wlsvy19/SweetChan-Release/releases/latest/download/installSweetChan.exe) |
| macOS (애플 칩 M1 이상) | [installSweetChan.dmg](https://github.com/wlsvy19/SweetChan-Release/releases/latest/download/installSweetChan.dmg) |

지난 판과 바뀐 날짜는 [릴리스](https://github.com/wlsvy19/SweetChan-Release/releases)에서 볼 수 있습니다. 내려받은 파일이 맞는지는 `SHA256SUMS.txt`의 체크섬과 견주어 확인할 수 있습니다.

## 설치

**윈도우**

1. `installSweetChan.exe`를 실행합니다. 관리자 권한 없이 내 계정에만 설치됩니다.
2. "Windows의 PC 보호" 창이 뜨면 **추가 정보 → 실행**을 누릅니다. 유료 서명 인증서를 쓰지 않아서 처음에 이 경고가 뜹니다.
3. 설치가 끝나면 바로 실행되고, 작업 표시줄 오른쪽 알림 영역에 아이콘이 생깁니다.

**macOS**

1. `installSweetChan.dmg`를 열고 `SweetChan`을 `Applications` 폴더로 끌어 놓습니다.
2. 처음 열 때 "확인되지 않은 개발자" 경고가 뜨면 **시스템 설정 → 개인정보 보호 및 보안**으로 가서 SweetChan 옆의 **그래도 열기**를 누릅니다. 애플 유료 인증을 받지 않아서 처음 한 번 이렇게 해야 합니다.
3. 실행되면 화면 위쪽 메뉴 막대에 아이콘이 생깁니다.

## 쓰는 법

1. 탐색기(맥은 Finder)에서 **Shift를 누른 채** 파일을 클릭하고 끌기 시작합니다. 놓을 때까지 Shift를 계속 누르고 있습니다.
2. 커서 둘레에 원형 메뉴가 뜨면 바꾸고 싶은 형식의 칸 위로 가져갑니다. 가운데에 만들어질 파일 이름이 보입니다.
3. 놓으면 원본 옆에 새 파일이 생기고, 가운데에 ✓와 함께 알려 줍니다. 같은 이름의 파일이 이미 있으면 이름 뒤에 번호를 붙입니다.
4. 가운데나 메뉴 밖에 놓거나, Shift를 떼거나, Esc를 누르면 취소됩니다.

같은 종류의 파일 여러 개를 한꺼번에 끌어도 됩니다. 메뉴에는 끌어온 파일 종류에 맞는 형식만 나옵니다. 종류가 섞여 있으면 가운데에 "형식이 섞여 있어요"라고 나오고 바꾸지 않습니다.

## 바꿀 수 있는 형식

| 끌어온 파일 | 바꿀 수 있는 형식 |
|---|---|
| md | Word · 한글 · PDF · HTML · txt |
| Word (.docx) | md · 한글 · txt |
| 한글 (.hwpx, .hwp) | md · Word · txt |
| txt | md · Word · 한글 |
| html (.html, .htm) | md · PDF · txt |

한글 문서는 `.hwpx`로 만듭니다. html을 PDF로 바꿀 때는 원본 모양 그대로 인쇄하되, 인터넷에 있는 그림·글꼴은 불러오지 않고 페이지 안의 스크립트도 돌리지 않습니다. 다른 형식은 차례로 늘어날 예정입니다.

## 그 밖에

- 컴퓨터를 켤 때 자동으로 실행하려면 아이콘의 메뉴에서 **로그인할 때 자동 실행**을 켭니다.
- 끄려면 아이콘의 메뉴에서 **종료**를 누릅니다.
