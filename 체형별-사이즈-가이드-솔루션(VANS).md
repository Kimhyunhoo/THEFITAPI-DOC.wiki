## 1. THEFIT CLOHTING API 라이브러리 파일 추가
상품 상세페이지에 아래의 주석 설명에 따라 코드를 삽입해주세요.
사용하고 있는 jQuery, sly, slick 라이브러리가 있다면 동일 스크립트 삽입은 생략하셔도 됩니다.               
※ 단(!) 스크립트의 버전을 사전에 공유해주세요!

```
<!-- <head></head> 태그 내 제일 마지막에 코드를 추가해주시기 바랍니다. -->
<link href="https://d35st73gclhdrm.cloudfront.net/static_files/css/thefitClothing-modal.css" rel="stylesheet">`

<!-- <body></body> 태그 내 제일 마지막에 코드를 추가해주시기 바랍니다. -->
<script defer src="https://d35st73gclhdrm.cloudfront.net/partner_src/sly_slick.js"></script>
<script defer src="https://d35st73gclhdrm.cloudfront.net/partner_src/thefitClothing-modal.js"></script>
<script defer src="https://d35st73gclhdrm.cloudfront.net/partner_src/jquery.min.js"></script>
```

## 2. 사이즈 추천 애드온 버튼 생성
사이즈 추천 애드온 버튼이 생성될 수 있도록 ``<div>`` 요소(element)를 추가합니다.
```
<div class="thefitclothing-div" data-product-cd="${상품코드}"></div>
```
${상품코드}에 각 상품 상세페이지에서 사용하는 브랜드의 상품코드를 삽입해주세요. (e.g. 반스의 상품코드 : VN000W9T1O71)


## 3. 적용 예시
```
<!doctype html>
<html lang="en">
<head></head>

<body>
  <div class="thefitclothing-div" data-product-cd=${sample_product_code}>
  </div>
</body>

<!-- thefit lib import start -->
<link href="https://d35st73gclhdrm.cloudfront.net/static_files/css/thefitClothing-modal.css" rel="stylesheet">

<script defer type="text/javascript" src="https://d35st73gclhdrm.cloudfront.net/static_files/js/jquery.min.js"></script>
<script defer src="https://d35st73gclhdrm.cloudfront.net/partner_src/sly_slick.js"></script>
<script defer src="https://d35st73gclhdrm.cloudfront.net/partner_src/thefitClothing-modal-vans.js"></script>
<!-- thefit lib import end -->
</html>
```

## 4. 적용 결과
![image](https://user-images.githubusercontent.com/18414174/210368688-15ac6b3b-f9a1-4b13-8403-a7ffa4868cbd.png)
