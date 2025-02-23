### 1. THEFITAPI 라이브러리 파일 추가

- 상품 상세페이지 제일 마지막에 코드를 추가해주시기 바랍니다.
- 사용하고 있는 jQuery 라이브러리 보다 먼저 불러오는 경우 문제가 발생할 수 있습니다.
```
<script src="https://cfdist.thefitapi.com/size_b2b_publish/drmartens/jquery3.4.1.min.js" type="text/javascript"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/drmartens/thefitsize_depend_drmartens.min.js"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/drmartens/thefitsize_lib_drmartens_v2.min.js"></script>
```
<br>

### 2. 사이즈 추천 애드온 버튼 생성

- 사이즈 추천 애드온 버튼이 생성될 수 있도록 `<div>` 요소(element)를 추가합니다.<br>
  ex) `<div class="thefitshoes-div"></div>`<br>
- TFS_B2B_LIB 객체를 생성하고 init("APIKEY")를 수행하면<br> 
  해당 `<div>`에 사이즈 추천 애드온 버튼이 생성됩니다.
- APIKEY는 THEFIT 관리자가 전달해드립니다. KEY를 전달받지 못했거나 분실한 경우에는<br> 
  hyunho.kim@thefitshoes.com / seunghan.lee@thefitshoes.com 으로 연락주세요.
- CORS는 `www.drmartens.co.kr` 도메인에 대해서 허용되어 있습니다. 테스트 서버가 있다면 도메인 주소를 알려주시면 추가해드리겠습니다.

``` 
<div class="thefitshoes-div">
</div>

<script>
    var TFSOBJ = new TFS_B2B_LIB();
    TFSOBJ.init('8aec04c0-960e-4c8d-b0a5-d5e90a840129');
</script>
``` 
<br>

### 3. 적용 예시
```
<!doctype html>
<html lang="en">
<head></head>

<body>
  <div class="thefitshoes-div">
  </div>
</body>

<!-- thefit lib import start -->
<script src="https://cfdist.thefitapi.com/size_b2b_publish/drmartens/jquery3.4.1.min.js" type="text/javascript"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/drmartens/thefitsize_depend_drmartens.min.js"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/drmartens/thefitsize_lib_drmartens.min.js"></script>
<!-- thefit lib import end -->

<script>
  //상품 상세페이지 제일 마지막에 코드를 추가해주시기 바랍니다.
  var TFSOBJ = new TFS_B2B_LIB();
  TFSOBJ.init("전달받은 API KEY를 입력해주세요.");
</script>
</html>
```
<br>
