### 1. Add 'THEFITAPI' library
- Add the code below at the end of product detail page.
- (important) Add the code **AFTER** jQuery library.
```
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/dr_martens/jquery-3.3.1.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/dr_martens/thefitapi_depend_dr_martens.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_publish/dr_martens/thefitapi_lib_dr_martens.min.js"></script>
```
<br>

### 2. Create 'size recommendation' add-on button
- Add a `<div>` element to create a size recommendation add-on button.<br> 
  ex) `<div class="thefitshoes-div"></div>`<br>

- Create a TFS_B2B_LIB object and run init("APIKEY"), and the size recommendation add-on button is created in the corresponding `<div>`. 
- APIKEY will be given by THEFIT manager. If KEY is lost or not properly delivered, contact below.<br> 
  kimhyunho@thefitshoes.com / moto@thefitshoes.com
- CORS is allowed for the www.drmartens.co.kr domain server only. In order to add a running server or a test server, please contact below.
kimhyunho~
- CORS는 `www.drmartens.co.kr` 도메인에 대해서 허용되어 있습니다. 테스트 서버가 있다면 도메인 주소를 알려주시면 추가해드리겠습니다.<br> 
  kimhyunho@thefitshoes.com / moto@thefitshoes.com
``` 
<div class="thefitshoes-div">
</div>

<script>
    var TFSOBJ = new TFS_B2B_LIB();
    TFSOBJ.init("enter the APIKEY you received.");
</script>
``` 
<br>

### 3. Example of Application
```
<!doctype html>
<html lang="en">
<head></head>

<body>
  <div class="thefitshoes-div">
  </div>
</body>

<!-- thefit lib import start -->
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/dr_martens/jquery-3.3.1.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/dr_martens/thefitapi_depend_dr_martens.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_publish/dr_martens/thefitapi_lib_dr_martens.min.js"></script>
<!-- thefit lib import end -->

<script>
  //Add the code at the end of the product detail page.
  var TFSOBJ = new TFS_B2B_LIB();
  TFSOBJ.init("Enter the APIKEY you received.");
</script>
</html>
```
<br>
