## Process this file with automake to produce Makefile.in
AM_CFLAGS = @X_CFLAGS@ ${CFLAGS}
#LIBS = @X_LIBS@ -lX11 -lKXL

bin_PROGRAMS = geki2
geki2_SOURCES = boss.c misc.c game.c main.c opening.c\
	        load.c my.c ranking.c your.c\
	        boss.h extern.h ranking.h your.h game.h\
	        geki2.h load.h opening.h my.h misc.h
geki2_LDADD = @X_LIBS@ -lX11 -lKXL
