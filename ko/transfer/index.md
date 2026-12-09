---
layout: default
lang: ko
section: transfer
title: "Lowteq Breasts ShapeKey Transfer 사용법"
---

[BOOTH 상품 페이지](https://lowteq.booth.pm/items/9328455)

## 설치

다운로드한 ZIP 파일을 Blender에 끌어다 놓아 애드온을 설치합니다.

## 어떤 기능인가요?

아바타의 가슴 셰이프 키를 의상에 깔끔하게 전송할 수 있습니다.

## 사용법

Lowteq 탭에서 Lowteq Breasts ShapeKey Transfer를 열 수 있습니다.

오브젝트 모드에서 **셰이프 키를 전송받을 의상 메쉬를 선택한 다음** Lowteq Breasts ShapeKey Transfer를 엽니다.
**원본 바디**에 아바타의 바디 메쉬를 지정합니다.

**키 목록 새로 고침**을 클릭하고 전송할 셰이프 키를 체크합니다. 가슴 크기를 바꾸는 키만 선택합니다.

![원본 바디와 전송할 셰이프 키를 지정하는 패널]({{ '/transfer/images/transfer-settings.png' | relative_url }})

Airi의 `Breasts_Flat`처럼 다른 셰이프 키의 값이 1.0이어야 하는 키를 전송하려면 **셰이프 키 선행 조건 추가**를 클릭합니다. **출력 키**에는 `Breasts_Flat`을, **선행 키**에는 `Breasts_Small`을 지정합니다.

단단한 부품처럼 모양을 유지해야 하는 부분에는 **형상 유지 그룹**을 사용합니다.

**형상 유지 그룹 편집**을 클릭해 편집 모드로 들어갑니다.

![형상 유지 그룹의 Color ID를 지정하는 패널]({{ '/transfer/images/shape-preservation-groups.png' | relative_url }})

모양을 함께 유지할 부분의 정점을 선택한 다음, 해당 Color ID의 **설정**을 클릭합니다.

오브젝트 모드로 돌아가 **셰이프 키 전송**을 클릭합니다.

![Blender의 셰이프 키 전송 버튼]({{ '/transfer/images/transfer-button.png' | relative_url }})

처리에 약 1분이 걸립니다.

선택한 셰이프 키가 의상에 전송되었는지 확인합니다. 🎉
