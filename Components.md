## 💡 개발 목적
- 모든 페이지 & 컴포넌트에 공통으로 사용할 유지보수를 고려한 컴포넌트 작성

<br/>

## ⚙️ 참조
- 아래는 Button컴포넌트를 예로 작성하였습니다.
- 공통 컴포넌트이기 때문에 필요에 따라 얼마든지 수정하실 수 있습니다.

<br/>

## :deciduous_tree: 파일트리 `src/components/common/*` 
<div><img src="https://user-images.githubusercontent.com/64674174/227702165-96f6c683-6af6-4e74-9f0d-fdcb1916e02f.png" border="0"></div>

- BarTypeItem.tsx: 가로 타입 카드 컴포넌트
  - 사용예시: 마이페이지 구매내역 `src/pages/Mypage/OrderList.tsx` :point_down:
<table align="center"><tr><td align="center" width="100%">cardType="barType"</td></tr><tr><td><img src="https://user-images.githubusercontent.com/64674174/227697407-6e674df4-344b-4f77-8235-e0caa78116f0.png" width="100%" border="0"></td></tr></table>

- Button.tsx: 버튼
- CardTypeItem.tsx: 세로 타입 카드 컴포넌트
  - 사용예시: 홈 큐레이션 `src/components/Home/Curation.tsx`, 마이페이지 찜 `src/pages/Mypage/WishList.tsx` :point_down:
<table align="center"><tr><td align="center" width="100%" colspan="2">cardType="cardType"</td><td align="center" width="100%">cardType="ImageCardType"</td></tr><tr><td width="33.3333%" align="center"><img src="https://i.ibb.co/hX1jZBm/2023-03-25-135413.png" height="300px" border="0"></td><td width="33.3333%" align="center"><img src="https://i.ibb.co/3k7gC5v/2023-03-25-135431.png" height="300px" border="0"></td><td width="33.3333%" align="center"><img src="https://i.ibb.co/1mhs1xR/2023-03-25-135455.png" height="300px" border="0"></td></tr></table>

- HeartButton.tsx: 찜하기 하트 버튼
- Input.tsx: 인풋
- Pagination.tsx: 페이지네이션
- ProductCard.tsx: 카드 스타일을 정의하기 위한 컴포넌트
- Title.tsx: h1, h2, h3, h4 제목 컴포넌트

<br/>

## :skull: 인터페이스
<img src="https://user-images.githubusercontent.com/64674174/227702311-1e2a68c8-7b02-440b-bb56-2a68c7b85073.png" width="100%" border="0">

- [필수] buttonType: 스타일 정의
- [선택] width: 너비값
- [선택] height: 높이값
- [선택] children:  내용 ex) 텍스트, 아이콘
- [선택] onClick: 클릭이벤트

<br/>

## 컴포넌트

> 모든 페이지 & 컴포넌트에 유동적으로 사용할 공통 컴포넌트 정의

<img src="https://user-images.githubusercontent.com/64674174/227702332-cc26f648-b6a2-45a8-9452-efa3322d05ed.png" width="100%" border="0">

<br/><br/>

- 적용예시 `src/components/common/BarTypeItem.tsx` :point_down:
<img src="https://user-images.githubusercontent.com/64674174/227702354-3d460559-8958-417e-9d8b-1d93356b7772.png" width="100%" border="0">

<br/><br/>

## 스타일 컴포넌트

<img src="https://user-images.githubusercontent.com/64674174/227702367-9d031770-e433-4617-8cb2-4896570992e6.png" width="100%" border="0">

- skyBlue: 시그니처 버튼
  - 사용예시: 상품 디테일 페이지 `src/components/productDetail/ProductInfo.tsx` :point_down:
<table align="center"><tr><td>default</td><td>hover</td></tr><tr><td><img src="https://user-images.githubusercontent.com/64674174/227698288-dfc379ba-e76d-4142-a4ef-4cbb21da2a02.png" width="100%" border="0"></td><td><img src="https://user-images.githubusercontent.com/64674174/227698289-725166cf-6ba5-4965-938f-abe4087fb029.png" width="100%" border="0"></td></tr></table>

- transparent: 배경색없이 텍스트나 아이콘만 있는 버튼
  - 스타일 적용예시: 홈 헤더 :point_down:
<div align="center"><img src="https://user-images.githubusercontent.com/64674174/227699567-b6401375-4538-4f48-8f20-3df3f10fe185.png" border="0"></div>

- borderGray: 배경색 X, 테두리 O
  - 사용예시: 마이페이지 구매내역 `src/pages/Mypage/OrderList.tsx` :point_down:
<div align="center"><img src="https://user-images.githubusercontent.com/64674174/227700153-38b821e4-6071-4b15-8c2d-132111efbc4e.png" border="0"></div>

- disable: 배경색 O, 테두리 X 아무런 상호작용없는 버튼 (사용불가하거나 사용완료된 버튼임을 표시하는 용도)
  - 사용예시: 마이페이지 구매내역 `src/pages/Mypage/OrderList.tsx` :point_down:
<div align="center"><img src="https://user-images.githubusercontent.com/64674174/227699967-481cbf25-3541-46f2-bda2-fede0920e16e.png" border="0"></div>

- default: 아무런 스타일이 적용되지 않았을때, 기본적으로 출력되는 버튼 스타일
  - 사용예시: 상품 디테일 페이지 `src/components/productDetail/ProductInfo.tsx` :point_down:
<table align="center"><tr><td>default</td><td>hover</td></tr><tr><td><img src="https://user-images.githubusercontent.com/64674174/227698288-dfc379ba-e76d-4142-a4ef-4cbb21da2a02.png" width="100%" border="0"></td><td><img src="https://user-images.githubusercontent.com/64674174/227698289-725166cf-6ba5-4965-938f-abe4087fb029.png" width="100%" border="0"></td></tr></table>

