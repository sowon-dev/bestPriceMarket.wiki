1. 전체 사용 색상 (배경색) : 흰색 (#ffffff)   
   
2. 버튼 관련 색상   
https://i.imgur.com/wiMYibQ.gif
![](https://i.imgur.com/wiMYibQ.gif)
- 버튼색상 : 검정색 (#000000)   
- 버튼안의 글자색상 : 흰색 (#ffffff)   
- 마우스 오버시 버튼색상 : 선색 - 검정색 (#000000) 내부 - 흰색 (#ffffff)    
- 마우스 오버시 글자색상 : 검정색 (#000000)   

```   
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
```  