---
layout: post
title: DB숙제 151103
permalink: new-page.html
description: DB숙제 - db응용프로그램 조사입니다.
date: 2015-11-03 15:35:57 +09:00
---

##DB 숙제 151103
###c++에서 mysql 사용 예제

* Mysql 홈페이지에서 Mysql Community Server를 설치한다.
* 비쥬얼스튜디오에서 포함 디렉터리와 라이브러리 디렉터리를 설정한다.
* 포함 디렉터리를 눌러서 Mysql 설치경로를 Include 해준다.
* 

````c++					    
    #include <my_global.h>
    #include <mysql.h>
    
    #pragma comment(lib, "libmySQL.lib")
    
    #define DB_HOST "192.168.0.2"	// DB IP주소 또는 도메인 또는 localhost
    #define DB_USER "USER_ID"		// DB접속 계정 명
    #define DB_PASS "USER_PWD"		// DB접속 계정 암호
    #define DB_NAME "DB_NAME"		// DB 이름
    
    int main(int argc, char **argv)
    {
    	printf("MySQL client version: %s\n", mysql_get_client_info());
    
    	MYSQL *connection=NULL, conn;
    	MYSQL_RES *sql_result;
    	MYSQL_ROW sql_row;
    	int query_stat;
    
    	// 초기화
    	mysql_init(&conn);
    
    	// DB 연결
    	connection = mysql_real_connect(&conn, DB_HOST,	DB_USER, DB_PASS,DB_NAME, 3306,(char *)NULL, 0);
    	if(connection==NULL)
    	{
    		fprintf(stderr, "Mysql connection error : %s", mysql_error(&conn));
    		return 1;
    	}
    	
    	//한글사용을위해추가.
    	mysql_query(connection,"set session character_set_connection=euckr;");
    	mysql_query(connection,"set session character_set_results=euckr;");
    	mysql_query(connection,"set session character_set_client=euckr;");
    
    
    	// Select 쿼리문
    	char *query =  "SELECT * FROM admin";	// From 다음 DB에 존재하는 테이블 명으로 수정하세요
    	query_stat=mysql_query(connection,query);
    	if (query_stat != 0)
    	{
    		fprintf(stderr, "Mysql query error : %s", mysql_error(&conn));
    		return 1;
    	}
    
    	// 결과출력
    	sql_result=mysql_store_result(connection);
    	while((sql_row=mysql_fetch_row(sql_result))!=NULL)
    	{
    		printf("%2s %2s %s\n",sql_row[0],sql_row[1],sql_row[2]);
    	}
    	mysql_free_result(sql_result);
    
    	// DB 연결닫기
    	mysql_close(connection);
    
    	return 0;
    }
````  