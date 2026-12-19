# 08 · Aragal 연구 기록 연결

[목차](README.md) · [English](../en/08-aragal.md) · [PDF](../Nonas-1.2.1-KO.pdf)

## 특정 버전의 연구 근거 연결하기

![가상의 Aragal 연구 기록 F001의 두 번째 버전을 예제 문단에 연결한 화면](../images/research.png)

이 실습은 Aragal의 근거 파일이 있을 때만 진행합니다. 내려받은 예제에는 이 연결이 없습니다. 두 프로그램은 선택한 기록을 로컬 파일로 주고받습니다.

1. Aragal에서 근거를 골라 내보냅니다. Nonas의 결과 문장이나 Method를 열고 **Method details**의 책갈피 아이콘으로 **Research sources**를 엽니다.
2. `.aragal-evidence.json` 파일을 고르고 프로젝트, Tactic, 근거 ID, 버전과 방법 발췌문을 대조하세요. **Link source**를 누르면 본문은 그대로 두고 근거가 연결됩니다.
3. 그림도 가져오려면 **Figure Library → Import from Aragal**을 엽니다. 대상 패널을 확인하세요. 이미 그림이 있는 패널에는 후보로 추가해서 비교할 수 있습니다.
4. 새 버전을 받으면 기존 기록과 비교합니다. 검토 중에는 두 연결을 함께 유지하거나 **Replace link**로 교체할 수 있습니다.

> 연구 출처를 처음 저장하기 전에 모든 기기를 업데이트하세요. 첫 저장에서 프로젝트가 형식 7로 전환되고 이전 JSON이 `backups/`에 보관됩니다.

## 논문에 채택한 연결 정보를 Aragal로 보내기

![Aragal publication에 표시되는 집필 단위 한 개와 A001-S01-T01, F001, v2](../images/publication.png)

1. **Project menu → Aragal publication**에서 패널, 집필 단위, Method에 연결된 건수를 확인합니다. 위치를 누르면 문장으로 이동하거나 해당 그림을 비교할 수 있습니다.
2. **Check update**에서 같은 프로젝트, Tactic, 근거 ID의 새 파일과 비교합니다. 후보 그림은 실제로 채택한 뒤에만 원고 사용 기록에 들어갑니다.
3. **Export for Aragal**을 선택합니다. 검색으로 일부 행을 숨겨도 내보내기 대상인 연결 전체가 저장됩니다. 이미지가 누락됐거나 한 단위에서 같은 근거의 여러 버전을 사용 중이면 먼저 정리하세요.
4. `.nonas-publication.json`을 Aragal로 옮겨 불러온 뒤 검토합니다. 패널, 번호, 출처가 달라지면 다시 내보내세요.

> 파일에는 원고 제목, 개정 번호, ID, 버전과 표시 이름이 포함됩니다. 원고 본문, 방법 발췌문과 이미지는 제외됩니다. 공유 전에 내용을 확인하세요.

---

[← 백업과 Google Drive](07-storage.md) · [목차](README.md)
