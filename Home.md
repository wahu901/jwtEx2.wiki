  JWT 實作部分改用 payara 內附的 nimbus-jose-jwt.jar
  增加於 JSF & EJB 應用範例
測試方式： 用 Brower 執行
1.	執行登入  http://localhost:8080/jwtEx2/servlet?name=devadmin&password=Abcd1234
2.      執行執行有保護的  http://localhost:8080/jwtEx2/resources/sample/stateful
3.	再執行執行有保護的  http://localhost:8080/jwtEx2/faces/home.xhtml
