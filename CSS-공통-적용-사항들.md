
1. 전체 사용 색상 (배경색) : 흰색 (#ffffff) - default 색이 흰색이기 때문에 특별한 경우를 제외하고는 색 설정 필요 없음  
   
2. 버튼 관련 색상   
![](https://i.imgur.com/wiMYibQ.gif)
- 기본 버튼 색상 : 검정색 (#212529)   
- 시본 버튼안의 글자색상 : 흰색 (#fff)   
- 마우스 오버시 버튼색상 : 흰색 (#fff)-default라 설정할 필요 없음    
- 마우스 오버시 글자색상 : 검정색 (#212529)   
- 버튼 외부 선 색 : 검정색 (#212529)   

아래는 기본적인 버튼 css입니다.   
색깔은 변경하지 마시고 크기 등 필요에 따라 수정하여 사용하시면 됩니다.
``` 
  <style type="text/css">  
.btn {
    border-radius: 4px; 
    background: #212529;
    color: #fff;
    padding: 7px 45px;
    display: inline-block;
    margin-top: 20px;
    border: solid 2px #212529; 
    transition: all 0.5s ease-in-out 0s;
}
.btn:hover,
.btn:focus {
    background: transparent;
    color: #212529;
    text-decoration: none;
}
</style>
```  
   
3. 본문 크기 - width : 900px   
아래는 css파일이 웹상에 있어 수정이 불가한 경우에 참고하시면 됩니다.   
본문이 container로 덮혀 있을 경우라 가정한 경우입니다.    
&lt;head&gt;&lt;/head&gt; 사이에 넣어주시면 됩니다.      
``` 
  <style type="text/css">
     .container{
        width : 900px !important;
     }
  </style>
``` 