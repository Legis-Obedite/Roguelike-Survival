# Roguelike Survival

**Engine:** Unreal Engine 5.8
**Updated:** 2026-10-26
**Platform:** Windows

<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/c0813182-9d83-40b9-ba99-8d07c1a23534" />

Survivors Roguelike - Multiplayer Game Template 기반으로
개발한 로그라이크 서바이벌 프로젝트입니다.

자동 공격, 경험치, 레벨업, 진화 조건, 기본 적 AI, 웨이브, 드롭, 상자, 캐릭터 구매, 저장, 기본 UI는 기존 템플릿을 활용했습니다.
모델, 스켈레톤, 원본 애니메이션 등은 Epic Store의 Paragon 리소스를 활용했습니다.

## Download

### [Windows 빌드 다운로드] (https://drive.google.com/file/d/1GIcO7cqGJJ3k_sDCIONA3Myvp2SKze4S/view?usp=sharing)
## Gameplay Video

### [게임 플레이 영상]
https://youtu.be/nwsaq0U5DMM
### [캐릭터 해금 영상]
https://youtu.be/ukmXn8_soLg
### [테스트 맵 플레이 영상]
https://youtu.be/h9leDndiSi0

## A. 새로 추가한 부분

1. Siege 원거리 적

- BP_Enemy_Siege 및 전용 BP_Enemy_Siege_Projectile를 추가하였습니다.
- 플레이어 추적 후 공격 범위 내부에 플레이어가 들어오면 멈춰서 사격을 실행하게 했습니다.
- 발사 시점 플레이어 위치를 조준하는 직선 투사체. 발사 후 유도 없음. 초기 속도 600cm/s로 플레이어가 공격 인식 후 충분히 회피할 수 있게 속도를 고려했습니다.
- 30초 주기로 소환되며 일반 적과 구분을 위해 Minion_Lane_Siege_Dusk 외형을 사용했습니다.
- 사격, 사망 애니메이션의 몽타주를 생성 및 연결하였으며, 게임 종료 시점에 전용 추적 및 공격 타이머를 정리하여 공격하지 않게 하였습니다.

위치: /Game/SurvivorsTemplate/Blueprints/Enemies/BP_Enemy_Siege, /Game/SurvivorsTemplate/Blueprints/Abilities/BP_Enemy_Siege_Projectile

2. Grux 보스전

기존 템플릿에는 보스 몬스터가 존재하지 않아 새로 BP_Boss_Grux를 구현하였습니다.

- Paragon 영웅 Grux를 활용하여 제작하였으며, 기존 캐릭터 스케일을 1.8배, 이동속도는 420으로 적용하여 보스 몬스터의 느낌을 살렸습니다.
- 행동 로직은 추적 → 정지 및 방향 정렬 → 공격 준비 → 공격 판정 → 공격 후 대기 → 추적 재개로 구성하였습니다.
- 전방 부채꼴 휘두르기와 보스 중심 원형 하울링을 번갈아 사용합니다.
- 붉은 반투명 범위에 내부 표시가 차오르며 발동 시점을 플레이어가 시각적으로 확인할 수 있게 하였습니다.
- 하울링은 더 긴 준비 시간을 가지며, Ultimate_Roar 모션과 사운드에 맞춰 효과를 유지한 채 범위 내 플레이어에게 주기적으로 피해를 적용하게 하였습니다.
- 회전 애니메이션을 적용하여 플레이어 방향으로 자연스럽게 회전하도록 하였으나, 플레이어가 보스의 정면에 가까우면 회전 준비를 생략하도록 하였습니다.
- 게임 시작 후 10분이 지나면 등장하며, 기존 템플릿에서 10분 동안 버티면 클리어하는 조건을 변경하여 보스 처치시 클리어로 변경하였습니다.

위치: Blueprints/Enemies/BP_Boss_Grux, Blueprints/System/BP_Game_Manager 및 Grux 전용 몽타주.

3. 하울링 파동 VFX

- 흰색 계열의 확산되는 소닉 웨이브 연출을 새롭게 만들었습니다.
- 원형 파동, 가장자리 잔광, 연무 등으로 음파 느낌을 연출하였습니다.
- 붉은색 공격 예고와 흰색 공격 효과를 구분하여, 모션과 소리, 판정 시간에 연결하였습니다.

4. 경험치 자석

- BP_Magnet_Pickup을 추가하여, 기존 픽업 수집 및 소멸 구조를 재사용하였습니다.
- 필드 일반 경험치를 플레이어에게 날아오게 하여 획득하며, 이동하는 플레이어를 추적하는 동작을 추가하였습니다.
- 엘리트 보상 BP_Soul_Elite는 경험치 수집 대상에서 제외되며, 수집되는 경험치의 중복 지급 방지 기능을 추가하였습니다.
- 포션, 골드와 함께 상자의 랜덤 드롭 후보에 추가하였습니다.

관련: BP_Magnet_Pickup, BP_Soul, BP_Stash.

### 5. 테스트 맵과 테스트 도구

- 장애물 없는 바닥의 테스트 맵을 구현하였습니다.
- 일반, 원거리, 엘리트, 보스를 버튼을 눌러 한 마리씩 랜덤 위치에 소환하는 식으로 테스트 플레이가 편리하게 만들었습니다.
- 공격능력 4개, 패시브 4개를 버튼으로 획득할 수 있으며, 반복하여 클릭할 경우 단계별로 레벨업을 할 수 있게 만들었습니다.
- 최대 레벨 공격 능력은 진화 조건 충족 시에 한 번 더 클릭할 경우 진화하며, 조건 미달 및 완료 상태에서는 동작하지 않게 만들었습니다.

위치: /Game/SurvivorsTemplate/Testing/BP_Test_Game_Manager, WB_EnemyTestControls.

### 6. 클리어 화면

- WB_StageResults를 추가하여 승리 문구, 처치 수, 로비 복귀 버튼이 포함된 클리어 화면을 제작하였습니다.
- 단 테스트 맵은 보스 처치시에도 계속해서 테스트가 가능하도록 클리어 조건에서 제외하였습니다.

### 7. 옵션

- WB_Options을 제작하여 전체 음량, 해상도, 화면 모드, 품질 프리셋, 수직 동기화 기능을 추가하였습니다.
- 음량 저장 및 화면 설정 기능을 분리하여 음량만 변경하면 화면 설정은 재적용하지 않도록 하였습니다.
- 스테이지에서 로비 복귀 버튼을 누를 경우 오입력 방지를 위해 확인 창을 추가하였고, 로비에도 메인 메뉴 복귀 확인창을 추가하였습니다.

## B. 기존 템플릿에서 변경 및 개선한 부분

### 1. 캐릭터 및 적 애니메이션

| 구분 | 최종 구성 |
|---|---|
| 세레스(Serath) | 초기 능력 철퇴 |
| 스패로우(Sparrow) | 초기 능력 바람 화살 |
| 페이즈(Phase) | 초기 능력 벼락 |
| 기드온(Gideon) | 초기 능력 빙염 폭발 |
| 일반 적 | Paragon 미니언으로 교체 |
| 엘리트 | Iggy & Scorch로 교체 |

- 모든 캐릭터는 Paragon 에셋을 활용하였습니다.
- 기존 모션의 조건을 변경하여 등장 모션은 로비에서만 유지하고 플레이 맵에서는 생략하게 하였습니다.
- 3인칭 애니메이션을 탑다운 이동에 맞게 연결하고 이동 방향을 바라보도록 조정하였습니다.
- 캐릭터 교체 시 이전 머티리얼 오버라이드 문제로 색상이 이상해지는 문제를 해결하기 위해 머티리얼 오버라이드 초기화 기능을 추가하였습니다.
- Siege 몽타주 슬롯 연결 및 사망 시 마지막 자세를 유지하도록 변경하였습니다.
- 엘리트 몬스터의 이동속도, 군중 충돌, 회전 속도 등을 조정하여 일반 몬스터에게 경로가 막히는 문제와 플레이어를 제대로 추적하지 못하는 문제를 개선하였습니다.

### 2. 능력 성장 밸런스

패시브 보정 전 기록 수치입니다.

| 능력 | Lv1 | Lv2 | Lv3 | Lv4 | Lv5 |
|---|---|---|---|---|---|
| 바람 화살 | 피해 15, 투사체 하나, 재사용 대기시간 1초 | 투사체 하나 추가 | 피해 20 | 재사용 대기시간 0.85초 | 투사체 하나 추가 |
| 철퇴 | 피해 5, 반경 300, 재사용 대기시간 1초 | 반경 375 | 피해 8 | 재사용 대기시간 0.85초 | 반경 468.75 |
| 빙염 폭발 | 피해 10, 반경 150, 재사용 대기시간 2초 | 반경 210 | 피해 15 | 반경 294, 재사용 대기시간 1.7초 | 피해 20 |
| 벼락 | 피해 20, 반경 150, 공격 횟수 1회, 재사용 대기시간 2초 | 공격 횟수 1회 추가 | 재사용 대기시간 1.7초 | 피해 25 | 공격 횟수 1회 추가 |

게임 초반 일반 적의 체력 15를 기준으로 단일 공격인 화살의 경우 한 발에, 범위 공격인 철퇴의 경우 세 번 타격시 처치되도록 밸런스를 맞췄습니다.
벼락은 대상 위치의 범위 공격이며 2, 5레벨에 공격 횟수가 증가합니다.
빙염 폭발은 공격 범위와 연출 크기를 함께 증가시키고, 기존 템플릿에서 다른 캐릭터가 획득하지 못하는 문제도 해결하였습니다.

### 3. 진화 효과

| 능력 | 최종 진화 |
|---|---|
| 바람 화살 | 투사체 두 개 추가, 최대 레벨시 총 5발 |
| 철퇴 | 한 바퀴 회전 직후 재시전, 쿨타임 없이 연속 회전 |
| 빙염 폭발 | 2초 슬로우 및 지속 피해 |
| 벼락 | 잔류 번개로 장판 지속 피해 |

철퇴 회전은 기존 캐릭터에 부착되어 있어 캐릭터 회전 시 캐릭터 회전 방향에 따라 연출이 어색해지는 부분을 고쳐 독립적으로 실행되게 만들었습니다.
빙염 폭발의 경우 상태 이상 갱신, 종료 복구 및 지속 피해 중복 제한을 구성했습니다.

### 4. 철퇴, 투사체 외형

- 세레스 무기 부분을 활용한 철퇴 전용 메시와 머티리얼을 구성하였습니다.
- 기존 해머 회전 VFX의 복사본을 만들어 재사용 하였습니다.
- 기존 머티리얼 활용 시 반사 잔상이 남는 문제를 Metallic, Specular 억제, Roughness 증가로 최소화 하였습니다.
- P_Sparrow_UltHit1를 생성하여 화살 적중 VFX를 초록색의 이펙트로 수정하였습니다.
- 기존 템플릿에 남아있던 공통 부모와 자식별 투사체 외형 설정의 영향을 정리하였습니다.

### 5. 웨이브, 경험치, 승리, 패시브

- 후반부 기존 템플릿의 구성 대신 일반 적 생성을 유지하였으며, 원거리 및 엘리트 적을 별도 주기로 생성하게 변경하였습니다.
- 일반 적 반복 간격은 기존 템플릿의 7초를 유지하였으나, 초기 오프셋은 제거하였습니다.
- 시간에 따른 일반 적의 수를 증가시켜 밸런스를 조절하였습니다. 적의 수는 0분 기준 10~20마리 생성 / 최대 45마리, 5분 기준 25~40마리 생성 / 최대 105마리, 10분 이후엔 40~60마리 생성 / 최대 165마리 입니다.
- 10레벨 이후 필요 경험치 양을 증가시켜 늘어난 적의 수에 맞춰 후반 성장 속도를 조정하였습니다.
- 기존 1.1배 곱연산 적용되던 이동속도 패시브를 기준 속도에 누적 증가율을 적용하는 합연산으로 변경하였습니다.

### 6. 오류 개선

| 문제 | 대응 |
|---|---|
| 적의 수가 많아질 경우 추적 정지 | 군중 MaxAgents 수 50에서 256으로 증가 |
| 높은 지형에 올라갈 경우 스폰 실패 | 내비 지면 기준점 재사용, 즉시 재귀 재시도 해제 |
| 투사체 적중 후 피해 누락 | 피해 대상을 HitActor 대신 이벤트 Other로 연결 |
| 부서진 상자 자리에 콜리전 발생 | 숨김 시 충돌 해제 후 복구 시에 재활성화 |
| Pickup, 시각 메시와 투사체 간섭 | 충돌 점검 및 투사체 대상 채널 재정비 |
| 과도한 투사체 경직 | 매 피격시 이동 정지를 해제 |
| 패배 및 게임 클리어 이후 Siege 공격 | 종료 시 전용 타이머 정리 |
| 테스트 맵에서의 레벨업, 보상 후 커서 사라짐 | 커서, 입력 모드, 뷰포트 포커스 복원 |

### 7. UI·UX

- 남색 패널 기반으로 금색 글자를 활용해 대비 효과를 의도하였습니다.
- 같은 스타일로 메뉴, 로비, HUD, 레벨업, 보상, 패배, 로딩 화면을 통일하였습니다.
- AI로 제작한 일러스트를 메인 메뉴 배경에 적용하였습니다.
- 캐릭터 해금 비용 및 글자 크기를 조정하였습니다.

### 8. 일시정지

- 기존 템플릿의 일시정지 창을 개편하여 설정·로비 복귀·게임 재개 기능을 추가하였습니다.



## C. 라이센스 

All rights reserved unless otherwise stated.

### Epic Games Assets

Paragon assets provided by Epic Games
- Asset Source: Epic Games / Fab
- Usage: Character models, animations, and visual effects
- License: Subject to the applicable Epic Games content license terms.

Survivors Roguelike - Multiplayer Game Template provided by Monster Tooth Studios (https://www.fab.com/listings/9662b194-6662-4a8b-b81a-b8506e28d413)
- Asset Source: Epic Games / Fab
- Usage: Game systems, Template
- License: Subject to the applicable Epic Games content license terms.
- ability icons provided by https://game-icons.net/ (cc by 3.0; no changes made), https://creativecommons.org/licenses/by/3.0/
- All other Demo models, animations, effects, meshes, textures, sounds provided by Epic Games free content

### Third-Party Assets
Sound assets provided by pixabay (https://pixabay.com/)
Minion attack sound : sword blade slicing flesh by universfield (https://pixabay.com/sound-effects/film-special-effects-sword-blade-slicing-flesh-352708/)
Siege attack sound : Sci-Fi Weapon Laser Shot 04 by daviddumaisaudio (https://pixabay.com/sound-effects/film-special-effects-sci-fi-weapon-laser-shot-04-316416/)
