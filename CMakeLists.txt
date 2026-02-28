cmake_minimum_required(VERSION 3.10)

project(reaper_osara)
set(CMAKE_CXX_STANDARD 20) 

add_subdirectory(include)
execute_process(
    COMMAND python 
    tools/makeConfigRc.py build/config.rc 
    src/resource.h src/settings.h
    WORKING_DIRECTORY ${CMAKE_SOURCE_DIR}
)


add_library(reaper_osara SHARED)
target_sources(reaper_osara
  PRIVATE
    src/buildVersion.h
	src/osara.h
	src/reaper_osara.cpp
	src/config.h
	src/config.cpp
	src/paramsUi.h
	src/paramsUi.cpp
	src/peakWatcher.h
	src/peakWatcher.cpp
	src/midiEditorCommands.h
	src/midiEditorCommands.cpp
	src/envelopeCommands.h
	src/envelopeCommands.cpp
	src/controlSurface.cpp
	src/exports.cpp
	src/fxChain.h
	src/fxChain.cpp
	src/translation.h
	src/translation.cpp
	src/updateCheck.h
	src/updateCheck.cpp
	src/uia.h
	src/uia.cpp
	src/reaper_osara.rc
	build/config.rc
)

target_include_directories(reaper_osara
  PRIVATE
	include
)

target_link_libraries(reaper_osara
  tinygettext
  fmt
  simpleson
  WDL
  user32
  ole32
  oleacc
  OleAut32
  Shell32
  Comdlg32
  Advapi32
  UIAutomationCore
  ws2_32
  Comctl32
)