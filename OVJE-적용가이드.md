### 1. THEFITAPI 라이브러리 파일 추가

- 상품 상세페이지 제일 마지막에 코드를 추가해주시기 바랍니다.
- 사용하고 있는 jQuery 라이브러리 보다 먼저 불러오는 경우 문제가 발생할 수 있습니다.

```
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/ovje/jquery-3.3.1.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/ovje/thefitapi_depend_ovje.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_publish/ovje/thefitapi_lib_ovje.min.js"></script>
```

<br>

### 2. 사이즈 추천 애드온 버튼 생성

- 사이즈 추천 애드온 버튼이 생성될 수 있도록 `<div class="thefitshoes-div"></div>` 를 추가합니다.<br>
- 자바스크립트 코드로 객체 생성 및 초기화 수행하면 `<div class="thefitshoes-div"></div>` 에 사이즈추천 버튼이 생성됩니다.  

``` 
<div class="thefitshoes-div">
</div>

<script>
    var TFSOBJ = new TFS_B2B_LIB();
    TFSOBJ.init("이메일로 전달해드리는 APIKEY");
</script>
``` 
<br>

- APIKEY는 THEFIT 관리자가 전달해드립니다. KEY를 전달받지 못했거나 분실한 경우에는<br> 
  kimhyunho@thefitshoes.com 으로 연락주세요.
- CORS는 `https://ovje.kr/` 도메인에 대해서 허용되어 있습니다. 테스트 서버가 있다면 도메인 주소를 알려주시면 추가해드리겠습니다.


### 3. 적용 예시
```
<!doctype html>
<html lang="en">
<head></head>

<body>
  <div class="thefitshoes-div">
  </div>
</body>

<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/vans/jquery-3.3.1.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/vans/thefitapi_depend_vans.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_publish/vans/thefitapi_lib_vans.min.js"></script>

<script>
    var TFSOBJ = new TFS_B2B_LIB();
    TFSOBJ.init("이메일로 전달해드리는 APIKEY");
</script>
</html>
```
<br>


### 4. 적용 결과
사용자 신발 정보 미입력 상태 |
------------ |
![](https://cfdist.thefitapi.com/shoes_b2b_images/b2b_docs/addon_button_ok_before.png)|

사용자 신발 정보 입력 상태 |
------------ |
![](https://cfdist.thefitapi.com/shoes_b2b_images/b2b_docs/addon_button_ok_after.png)|

API_KEY가 맞지 않거나 신발 사이즈 정보를 찾을 수 없을 때 |
------------ |
![](https://cfdist.thefitapi.com/shoes_b2b_images/b2b_docs/addon_button_not_found.png)|

