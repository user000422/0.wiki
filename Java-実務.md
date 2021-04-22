**フォームからPOSTされたデータの処理**
```java
public class SamplePost extends HttpServlet {
  public void Sample01() {
    String name = request.getParameter("name");
  }
}
```
<br>