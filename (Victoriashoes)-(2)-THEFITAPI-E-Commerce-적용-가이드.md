### 1. THEFITAPI E-Commerce 라이브러리 파일 추가

- 결제완료 페이지 제일 마지막에 코드를 추가해주시기 바랍니다.
- 아래 라이브러리(총 2개)를 추가하고 객체 생성 및 초기화하면 됩니다.

```
<script src="https://cfdist.thefitapi.com/shoes_b2b_depend/victoriashoes/jquery-3.3.1.min.js"></script>
<script src="https://cfdist.thefitapi.com/shoes_b2b_publish/victoriashoes/thefitapi_lib_victoriashoes_ecommerce.min.js"></script>

var TFSOBJ = new TFS_B2B_LIB();
TFSOBJ.init("~~~~~~~~~~~~APIKEY~~~~~~~~~~~~");
```
