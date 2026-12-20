# 시발고딕 (SibalGothic)
<img width="2560" height="1000" alt="SG1" src="https://github.com/user-attachments/assets/b9c7a6f1-ce03-411f-93e7-d4444a6ade2e" />

<strong>시발고딕(始發고딕/SibalGothic)</strong>은 링크 단축 서비스 [ssib.al](https://ssib.al)을 위해 제작된 단정하고 미니멀한 산세리프 폰트입니다.

[펴진고딕](https://github.com/Jihwan-Suh/PyeojinGothic)의 한글 베이스에 가로꼭지 디자인을 적용하고, 영문·숫자는 [Geist Sans](https://vercel.com/font)를 조합해 UI와 단축 링크 환경에 최적화했습니다.
<br><br>

## 특징

* **단정한 가로꼭지:** `ㅊ`, `ㅎ`, `ㄶ`, `ㅀ`의 상단 꼭지를 산돌고딕 Neo 등에서 사용하는 수평 직선으로 정돈해 차분하고 안정적인 인상을 줍니다.
  
* **한·영 밸런스:** `펴진고딕`의 한글 골격에 `Geist Sans (ss01)` 영문·숫자를 조합하고, 기준선과 시각적 비율을 한글에 맞춰 보정했습니다.
  
* **고정폭 전환 (`ss01`):** 단축 URL이나 코드처럼 `0O1Il` 구분이 필요한 영역에서 OpenType `ss01`을 켜면 영문·숫자가 고정폭(`Geist Mono`)으로 전환됩니다.
  
* **7종 웨이트 지원:** `Light(300)`부터 `Black(900)`까지 7종의 굵기와 완성형 한글 11,172자 전체를 지원합니다. (KS X 1001 2,350자 외의 확장 한글은 펴진고딕처럼 `Pretendard`의 자모를 기반으로 합니다.)
<br>

## 이미지로 보기
<img width="2560" height="2888" alt="Sg2" src="https://github.com/user-attachments/assets/dc41d165-b2f0-4cf4-afa8-f8fe52f9aab2" />

## Weights 일람
<img width="2560" height="2472" alt="SG3" src="https://github.com/user-attachments/assets/90be0095-be32-4f44-890c-4532cacdebd7" />

## ㅊ, ㅎ 적용 예시
<img width="2560" height="2424" alt="SG4" src="https://github.com/user-attachments/assets/60605f87-725d-4de6-ba75-ebe411d738f7" />

## 웹폰트로 사용
### 1. HTML

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/JinseoMyeon/SibalGothic@main/css/SibalGothic.css" />
```

### 2. CSS

`@import`로 불러오거나, 위 `<link>` 태그를 넣은 뒤 `font-family`를 지정합니다.

```css
@import url("https://cdn.jsdelivr.net/gh/JinseoMyeon/SibalGothic@main/css/SibalGothic.css");
```

### 3. 내장 고정폭(Geist Mono) & 숫자 옵션

별도 모노스페이스 폰트를 불러오지 않고 OpenType 속성이나 제공된 유틸리티 클래스(`.sibal-mono`, `.sibal-tnum`, `.sibal-zero`)로 바로 전환할 수 있습니다.

```css
/* Geist Mono 기반 고정폭 폰트 적용 */
.mono {
  font-feature-settings: "ss01" 1;
}

/* 통계·표·카운터에 고정폭 숫자(Tabular Figures) 적용 */
.tabular {
  font-feature-settings: "tnum" 1;
}

/* 숫자 0과 영문 O 구분 */
.slashed-zero {
  font-feature-settings: "zero" 1;
}
```

## 라이선스

시발고딕(SibalGothic)은 [SIL Open Font License 1.1](./LICENSE.txt)을 따릅니다.

* **허용:** 개인·상업적 용도의 무료 사용, 웹폰트 및 소프트웨어 임베딩, 자유로운 수정 및 재배포(동일 라이선스 유지)
* **제한:** 폰트 파일 자체의 단독 유료 판매, 수정된 파생 서체에 예약된 폰트 이름(`SibalGothic`) 사용

### 기반 서체 및 출처

시발고딕은 아래 오픈소스 서체들을 기반으로 제작되었습니다.

* [펴진고딕(Pyeojin Gothic)](https://github.com/Jihwan-Suh/PyeojinGothic) — 한글 기본 골격 (SIL OFL 1.1)
* [Geist](https://vercel.com/font) (`Geist Sans`, `Geist Mono`) — 영문·숫자 및 고정폭 글리프 (SIL OFL 1.1)

