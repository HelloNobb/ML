#
# Students' Makefile for the Malloc Lab
#
## 변수 정의 ====
TEAM = bovik
VERSION = 1
HANDINDIR = /afs/cs.cmu.edu/academic/class/15213-f01/malloclab/handin
## CC: 사용할 컴파일러 이름 ====
CC = gcc 
# CFLAGS = -Wall -O2 -m32 #이거는 32비트 모드용
## CFLAGS: 컴파일 옵션 ====
CFLAGS = -Wall -O2 -g # -Wall:모든정보표시/ -02:최적화 레벨2/ -g: 디버깅 정보 포함
## OBJS: 컴파일된 오브젝트 파일 목록 ====
OBJS = mdriver.o mm.o memlib.o fsecs.o fcyc.o clock.o ftimer.o
## 최종적으로 mdriver 실행파일 만드는 규칙 ====
# target: dependencies
# 	commands	
# 				>> dependencies 중 하나라도 수정되면 commands실행해서 target만든다.
mdriver: $(OBJS)  #최종적으로 만들고 싶은 실행파일이름: 'mdriver' ====
	$(CC) $(CFLAGS) -o mdriver $(OBJS)

mdriver.o: mdriver.c fsecs.h fcyc.h clock.h memlib.h config.h mm.h
memlib.o: memlib.c memlib.h
mm.o: mm.c mm.h memlib.h
fsecs.o: fsecs.c fsecs.h config.h
fcyc.o: fcyc.c fcyc.h
ftimer.o: ftimer.c ftimer.h config.h
clock.o: clock.c clock.h
## 'make handin' -> 자동으로 mm.c를 제출용 폴더에 복사함 ====
handin:
	cp mm.c $(HANDINDIR)/$(TEAM)-$(VERSION)-mm.c
## 'make clean' -> 빌드 찌꺼기(.o, 실행파일 등) 전부 삭제 ====
clean:
	rm -f *~ *.o mdriver

### 빌드 > 중간산출물 정리 > 제출 파일 복사