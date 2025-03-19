
# 테이블-릴레이션-파일 
# 속성 - 칼럼(column)-필드   
# 튜플 - 행(row)- 레코드 
# SQL의 개념 

# 기본키(primary key)
->고유식별자이고 독립성을 만족함 (유일성, 독립성, 최소성)
->보통 고유번호로 분류됨 
ex)학번:Stu_ID, 고객번호:cust_id

# 외래키(forgeinkey)(참조키)
각각의 기본키를 가르키는 참조키 
참조하는 테이블과 공유되는 키(참조테이블도 동일한 이름의 키를 가ㅋ지고 있어야 함)

# 후보키
고유식별은 가능하나 독립성을 만족하지 못함(유일성,최소성)
->기본키와 함께 묶여서 복합키로 쓰임 

SQL 작성/사용 방법

DBMS에 직접 입력 사용 

-python에서 사용하는 경우-

import sqlite3 #sql쿼리를 코드에 직접 포함시켜주는 라이브러리 

from sqlallchemy import create_engine, Column, Integer, String #객체생성방법도 있음 

-HTML 웹페이지 문서에 삽입도 가능하다-
<PHP + MySQL사용예시>

$nn = new mysqli("localhost", "user", "password", "database");

# SELECT 문으로 질의를 처리하는 방식 

SELECT 칼럼명(s) FROM 테이블명

(가져오는 속성 값들이 많을 경우) 
SELECT 칼럼명1, 칼럼명2, 칼럼명... From 테이블명 

# 비절차적 언어 :SQL은 비절차적인 언어이다.

어떻게 가져올 지가 아니라 어떤 데이터를 원할지 기술하기 때문.

# 절차적 언어

# 집계 함수, Group by 정렬 