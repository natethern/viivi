@echo off

rem
rem	viivi.bat
rem

rem	Copyright(c) 2003-2020 ilma <ilma@viivi.io> All rights reserved.

rem
rem	batch file to boot up Viivi on Windows systems
rem

rem	Change the argument values to change the memory storages assigned to the JVM.

rem    JVM stack size 512MB, minimum heap size 1024MB, maximum heap size 2048MB.

	rem	This is an example for usual environments (for PCs, Mac, etc.).
	rem	JVM stack size: 512MB, JVM minimum heap size: 1024MB, JVM maximum heap size: 2048MB

	rem	java -Dfile.encoding=UTF-8 -Xss512m -Xms1024m -Xmx2048m -jar %VIIVI_HOME%Viivi.jar %1 %2 %3 %4 %5 %6 %7 %8 %9
	java -Dfile.encoding=UTF-8 -jar %VIIVI_HOME%Viivi.jar %1 %2 %3 %4 %5 %6 %7 %8 %9

rem	end of file


