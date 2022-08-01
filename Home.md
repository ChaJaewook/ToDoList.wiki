# To Do List!

C#의 WPF를 이용한 제 연습용 프로젝트입니다.
사용 패턴은 MVVM을 사용하려 했지만 인터넷으로 알음알음 배우다보니 부족한 면이 있습니다.

# 사용기술
언어 : C#, XAML
패턴 : MVVM
DB : ACCESS DB

# PAGE구성
Page 구성은 크게 3부분으로 오늘, 이번주, 이번 달 페이지로 구성돼 있습니다.
Main Frame으로 구성 한 뒤 그 안에 To Do List, Week List, Calendar List 페이지를 붙이는 식으로 진행

## MainFrame
![image](https://user-images.githubusercontent.com/44600628/182165886-1ad5801a-ab98-44a2-9f7e-817871f9ac85.png)

 - **일정추가**버튼으로 해야 할일 추가
 - 페이지 선택하는 탭은 **Radio Button**을 통해 구현
 - 타이틀 바는 **최소화**, **최대화(노말화)**, **닫기** 버튼으로 구성

## To Do List(오늘 할 일)
![TodayListPage](https://user-images.githubusercontent.com/44600628/182164121-9f015f09-6e39-46a2-b1f8-3f5a0985ebb8.png)

 - 각 이슈별로 User Control로 제작
 - **완료** 버튼을 위해 해당 할일을 완료처리
 - **수정** 버튼을 통해 해당 할일을 수정하는 서브페이지 구성
 - **삭제** 버튼을 통해 해당 할일을 DB에서 삭제


## Week List(이번주 할 일)
![WeekListPage](https://user-images.githubusercontent.com/44600628/182166777-6ed9e636-2c83-405e-9cea-d48e69d21c58.png)

 - 주 별로 해야 할일 리스트업(ex 첫째 주, 둘째 주...)
 - **체크 박스**로 **완료** 버튼을 통해 일괄처리

## Calendar List(이번 달 할 일)
![CalendarListPage](https://user-images.githubusercontent.com/44600628/182167569-f5b27d32-01ea-47c1-9e3a-6c80d884eac7.png)

 - **달력구성**을 통한 해야할 일 리스트업
 - 달력 옆 버튼을 통해 **달마다 조회** 가능
 - 해당 할일에 **Context Menu**를 통해 할 일 추가, 수정, 삭제 가능

# SubPage

## 할 일 추가페이지(Sub)
![AddPage](https://user-images.githubusercontent.com/44600628/182168510-22837df6-80cf-44ea-af55-9ae2c43cf4a5.png)

## 수정 페이지(Sub)
![ModPage](https://user-images.githubusercontent.com/44600628/182168519-51c4fbd7-60d6-41ac-ba2f-19a1002775a4.png)
 - 할 일 추가, 수정기능 페이지는 하나의 Sub Form을 기반으로 인자에 따라 구분

