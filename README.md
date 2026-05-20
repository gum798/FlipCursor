# FlipCursor

macOS 화살표(arrow) 커서의 모양을 좌우로 미러링(horizontal flip)하는 메뉴바 앱.

> 마우스 동작 반전이 아닌, **커서 이미지 자체의 좌우 반전** 입니다. 시스템 기본 화살표 커서가 왼쪽 위를 가리키는 대신 오른쪽 위를 가리키도록 바꿉니다.

## 왜

- 왼손잡이용 커서 실험
- 시각적 변화 적응 훈련
- 접근성/UX 실험

## 상태

Pre-MVP. 접근 방식 검증 단계.

## 접근 전략

### Phase 1 — Mousecape 검증

먼저 [Mousecape](https://github.com/alexzielenski/Mousecape)로 macOS Tahoe(Darwin 25.2)에서 커서 교체가 작동하는지 검증.

1. Mousecape 설치
2. 현재 시스템 arrow 커서 캡처
3. 이미지 편집기로 horizontal flip
4. cape의 hotspot 좌표를 `(width - 1, 0)`으로 설정 (시각적 끝과 클릭점 일치)
5. cape 적용

Tahoe에서 정상 작동하면 cape 파일 배포만으로 끝. 추가 코드 불필요.

### Phase 2 — 독립 메뉴바 앱 (Mousecape 실패 시)

Mousecape이 Tahoe에서 작동하지 않으면 Swift로 직접 구현.

- **언어/툴**: Swift, Xcode 프로젝트
- **API**: `CoreCursor` private framework (Mousecape이 사용하는 것과 동일)
- **UI**: NSStatusItem 메뉴바 아이콘
- **토글**: 메뉴바 클릭으로 on/off (전역 hotkey 없음)
- **자동 시작**: LoginItem 등록 + UserDefaults로 마지막 상태 기억
- **타겟**: macOS Tahoe (26) 한정 (개인 환경 우선, 공개 시 확장)
- **서명**: 본인용 ad-hoc / Xcode 기본 서명

## v0.1 정의

- [ ] 메뉴바 아이콘
- [ ] 클릭 시 미러 on/off 토글
- [ ] 아이콘 상태에 따른 시각 차이 (filled / outline)
- [ ] About / Quit 메뉴
- [ ] LoginItem 자동 시작
- [ ] 마지막 토글 상태 복원

## 로드맵

| 단계 | 내용 |
|---|---|
| 개인 사용 | ad-hoc 서명, GitHub 공개 X |
| 코드 공개 | 무서명 GitHub Release, README에 Gatekeeper 우회 안내 |
| 서비스화 | Apple Developer ID 서명 + notarization |

App Store 배포는 `CoreCursor` private API 사용으로 **영구 불가**.

## 라이선스

미정 (공개 결정 시 MIT 예정).
