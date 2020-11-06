
## 1. 전체 사용 색상 (배경색)
흰색 (#ffffff) - default 색이 흰색이기 때문에 특별한 경우를 제외하고는 색 설정 필요 없음  
 
## 2. 기본 버튼 관련 색상 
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

## 3. 용도별 버튼 CSS
마우스 오버는 위의 버튼 그대로 동일
background컬러와 border컬러를 아래와 같이 개별적으로 변경해주세요.

```
//적용예시
background: #아래컬러;
border: solid 2px #아래컬러;
```

```
쓰기/등록용 버튼(초록) : #28A745 / rgb(40,167,69)
수정용 버튼(노랑) : #FFC107 / rgb(255,193,7)
삭제/취소용 버튼(빨강) : #DC3545 / rgb(220,53,69)
나머지 버튼 : 위와 통일
```

## 4. 본문 크기 - width : 900px   
- 아래는 css파일이 웹상에 있어 수정이 불가한 경우에 참고하시면 됩니다.   
본문이 container로 덮혀 있을 경우라 가정한 경우입니다.    
&lt;head&gt;&lt;/head&gt; 사이에 넣어주시면 됩니다.      
``` 
  <style type="text/css">
     .container{
        width : 900px !important;
     }
  </style>
``` 

## 5. 페이징 처리   
![](https://i.imgur.com/6cyn5WR.gif)   
- 아래의 소스코드를 뷰페이지에 붙여넣으시면 위 사진과 같은 페이징 CSS가 적용됩니다.   
- 적용되지 않는다면 기본 bootstrap이 적용되지 않은 경우로 https://getbootstrap.com/docs/4.5/getting-started/download/ 이 경로에서 다운받기 바랍니다.(제일 위에것)   
```   
<ul class="pagination justify-content-center">
   <li class="page-item"><a class="page-link" href="#">Previous</a></li>
   <li class="page-item"><a class="page-link" href="#">1</a></li>
   <li class="page-item"><a class="page-link" href="#">2</a></li>
   <li class="page-item"><a class="page-link" href="#">3</a></li>
   <li class="page-item"><a class="page-link" href="#">4</a></li>
   <li class="page-item"><a class="page-link" href="#">5</a></li>
   <li class="page-item"><a class="page-link" href="#">Next</a></li>
</ul>
```

## 6. CSS 아이콘 참고할 때
https://fontawesome.com/