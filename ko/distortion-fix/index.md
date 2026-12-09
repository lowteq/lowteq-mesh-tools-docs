---
layout: default
lang: ko
section: distortion-fix
title: ShapeKey Distortion Fix
---

<iframe class="guide-video"
  src="https://www.youtube-nocookie.com/embed/VBx3KxtD_Q8?playsinline=1"
  title="ShapeKey Distortion Fix 소개"
  width="560" height="315"
  referrerpolicy="strict-origin-when-cross-origin"
  allow="encrypted-media; picture-in-picture"
  allowfullscreen></iframe>

[BOOTH 상품 페이지](https://lowteq.booth.pm/items/9328455)

## 설치

ShapeKey Distortion Fix는 **Lowteq Breasts ShapeKey Transfer**에 포함되어 있습니다. 다운로드한 ZIP 파일을 Blender에 끌어다 놓아 설치합니다.

## 어떤 기능인가요?

셰이프 키로 인해 뒤틀린 의상이나 장식을 Basis 등의 기준 키를 바탕으로 보정할 수 있습니다.

## 사용법

의상 메쉬를 선택하고 보정할 셰이프 키를 활성화한 상태에서 **편집 모드**로 들어갑니다. **Lowteq** 탭에서 **ShapeKey Distortion Fix**를 엽니다.

보정할 영역의 정점을 선택합니다.

**기준 키**(基準キー)를 지정합니다. 비워 두면 **Basis**가 사용됩니다. **Fix**를 누르면 보정이 적용됩니다. **선택 영역 밖에도 적용**이 켜져 있으면 미리보기가 열립니다.

미리보기에서 **Alt + 마우스 휠**로 **전환 폭**(つなぎ幅R)을 조절합니다. **주변에 맞추기**를 켜거나 끄면서 보정한 부분이 주변 형상과 자연스럽게 이어지는지 확인합니다. 원하는 모양이 되면 **Enter**로 확정하거나 **Esc**로 취소합니다.

### 옵션

* **주변에 맞추기**(周囲に合わせる)를 켜면 선택한 부분이 선택 영역 밖의 형상에 자연스럽게 이어지도록 변형됩니다.
* **선택 영역 밖에도 적용**(選択外への影響)을 켜면 설정한 전환 폭 내에서 선택 영역 바깥쪽도 보정됩니다.
* **연결된 부분만**(接続のみ)을 켜면 선택 영역 밖에서는 선택한 부분과 연결된 영역만 보정됩니다. 분리된 부품은 영향을 받지 않습니다.

![‘연결된 부분만’과 ‘선택 영역 밖에도 적용’은 켜고 ‘주변에 맞추기’는 끈 설정]({{ '/distortion-fix/images/connector-settings.png' | relative_url }})

개별 부품의 뒤틀림을 보정할 때는 **연결된 부분만**을 켜고 **주변에 맞추기**를 끈 상태에서 실행합니다.

<div class="guide-comparison">
  <figure>
    <figcaption>보정 전</figcaption>
    <a href="{{ '/distortion-fix/images/connector-before.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/connector-before.jpg' | relative_url }}" alt="보정 전 연결 고리" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>보정 후</figcaption>
    <a href="{{ '/distortion-fix/images/connector-after.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/connector-after.jpg' | relative_url }}" alt="보정 후 연결 고리" width="600" height="624" loading="lazy" decoding="async"></a>
  </figure>
</div>

![‘주변에 맞추기’, ‘선택 영역 밖에도 적용’, ‘연결된 부분만’을 모두 켠 설정]({{ '/distortion-fix/images/strap-settings.png' | relative_url }})

뒤틀림이 있는 구간의 정점만 선택해 부분적으로 보정할 때는 **주변에 맞추기**를 켭니다.

<div class="guide-comparison">
  <figure>
    <figcaption>보정 전</figcaption>
    <a href="{{ '/distortion-fix/images/strap-before.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/strap-before.jpg' | relative_url }}" alt="보정 전 어깨 스트랩" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
  <figure>
    <figcaption>보정 후</figcaption>
    <a href="{{ '/distortion-fix/images/strap-after.jpg' | relative_url }}"><img src="{{ '/distortion-fix/images/strap-after.jpg' | relative_url }}" alt="보정 후 어깨 스트랩" width="764" height="964" loading="lazy" decoding="async"></a>
  </figure>
</div>
