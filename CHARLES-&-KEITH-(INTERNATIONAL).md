### 1. Add 'THEFITAPI' library
- Add the code below at the end of product detail page.
- (important) Add the code **BELOW** jQuery library.
```
<script src="https://cfdist.thefitapi.com/size_b2b_publish/charleskeith/jquery3.4.1.min.js"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/charleskeith/thefitsize_depend_charleskeith.min.js"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/charleskeith/thefitsize_lib_charleskeith.min.js"></script>
```
<br>

### 2. Create 'size recommendation' add-on button
- Add a `<div>` element to create a size recommendation add-on button.<br> 
  ex) `<div class="thefitshoes-div"></div>`<br>

- Create a TFS_B2B_LIB object and run init("APIKEY"), and the size recommendation add-on button will be created in the corresponding `<div>`. 
- APIKEY will be given by THEFIT manager. If KEY is lost or not properly delivered, contact below.<br> 
  hyunho.kim@thefitshoes.com / seunghan.lee@thefitshoes.com
- CORS is allowed for the "https://www.charleskeith.com" domain server only. In order to add a running server or a test server, please contact below.<br>
  hyunho.kim@thefitshoes.com / moto@thefitshoes.com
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
<script src="https://cfdist.thefitapi.com/size_b2b_publish/charleskeith/jquery3.4.1.min.js"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/charleskeith/thefitsize_depend_charleskeith.min.js"></script>
<script src="https://cfdist.thefitapi.com/size_b2b_publish/charleskeith/thefitsize_lib_charleskeith.min.js"></script>
<!-- thefit lib import end -->

<script>
  //Add the code at the end of the product detail page.
  var TFSOBJ = new TFS_B2B_LIB();
  TFSOBJ.init("enter the APIKEY you received.");
</script>
</html>
```
<br>
