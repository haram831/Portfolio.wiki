# Knitting UI System

## 1. Goal

이 프로젝트는 뜨개질의 제작 원리와 시각적 구조를 웹 UI 시스템으로 번역하는 것을 목표로 한다. 사용자는 일반적인 UI 컴포넌트를 배치하는 것이 아니라, 실제 뜨개질 도안을 계획하듯이 시작 코 수, 단 수, 단별 코 배열, 배색 정보를 정의하여 인터페이스를 생성할 수 있다.

## 2. Core Techniques

초기 버전에서는 대바늘뜨기의 기본 기법을 중심으로 시스템을 구성한다.

- Knit stitch / 겉뜨기
- Purl stitch / 안뜨기
- Cable stitch / 케이블뜨기

각 기법은 단순한 장식 패턴이 아니라, UI의 배경, 구분선, 카드, 전환 애니메이션, 레이아웃 구조로 사용될 수 있다.

## 3. Pattern Planning

사용자는 실제 뜨개질을 계획하듯이 UI 패턴을 정의할 수 있다.

- 시작 코 수를 지정할 수 있다.
- 전체 단 수를 지정할 수 있다.
- 각 단의 코 수를 배열로 다룰 수 있다.
- 배색 정보를 지정할 수 있다.
- 서로 다른 두 편물을 이어 붙일 수 있다.

## 4. Accidental Events

이 시스템은 완벽하게 정돈된 패턴이 아니라, 실제 뜨개질 과정에서 발생하는 실수와 우연성을 함께 표현한다.

- 코 빠뜨림
- 실 엉킴
- 불규칙한 코의 모양
- 유한한 실의 양

## 5. Interaction Model

기본 인터랙션은 **스크롤**과 뜨개질을 연결한다.

- 아래로 스크롤하면 편물이 짜인다.
- 위로 스크롤하면 편물이 풀린다.

## 6. Future Expansion

향후에는 코바늘 기법을 지원하여 더 다양한 편물 구조를 생성할 수 있도록 확장한다.

- 짧은뜨기
- 긴뜨기
- 사슬뜨기
- 원형 또는 방사형 패턴
- 입체적인 편물 구조

또한 우연적인 결과에 사용자가 개입할 수 있는 기능을 추가한다.

- 빠뜨린 코 수정하기
- 엉킨 실 풀기
- 스크롤이 진행될수록 코의 모양이 점차 규칙적으로 변함 (숙련도 상승 반영)

# Visual Assets
 
## Color Palette
### Base color
<img width="800" alt="AdobeColor-내 색상 테마 (3)" src="https://github.com/user-attachments/assets/b6f3c20f-e987-4a3b-bf23-316db2be6515" />

### color per project
프로젝트의 썸네일 이미지에서 컬러 팔레트를 추풀하여 css 변수에 적용
#### examples
<img height="500" alt="KakaoTalk_20260530_232135719" src="https://github.com/user-attachments/assets/e9274100-1552-4031-928e-2f4fe7f900fe" />
<img height="500" alt="AdobeColor-내 색상 테마 (5)" src="https://github.com/user-attachments/assets/67607b4b-d356-452e-bb07-ed32591a0069" />
<br><br>
<img height="500" alt="KakaoTalk_20260530_232120790" src="https://github.com/user-attachments/assets/d96cdb32-c783-43b6-a119-4519d1317c1a" />
<img height="500" alt="AdobeColor-내 색상 테마 (6)" src="https://github.com/user-attachments/assets/716c3d89-2e87-40ed-85c0-5ad8e70289fe" />

## Unit Design
아직 미정
