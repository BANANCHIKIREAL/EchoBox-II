cmake_minimum_required(VERSION 3.16)
project(EchoBoxII VERSION 5.1.1 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_AUTOMOC ON)
set(CMAKE_AUTORCC ON)
set(CMAKE_AUTOUIC ON)

find_package(Qt6 REQUIRED COMPONENTS Core Gui Widgets Multimedia MultimediaWidgets Network)

set(APP_ICON_SOURCES "")
if (MINGW)
    # CMake's built-in .rc handling feeds every -I of the target (including
    # the AUTOMOC/Qt include dirs) into windres' internal preprocessor call,
    # which chokes on paths containing spaces (this project lives under
    # "VS Code pojects"). The .rc has no preprocessor directives at all, so
    # just invoke windres directly with none of that.
    find_program(WINDRES_EXECUTABLE NAMES windres REQUIRED)
    set(APP_ICON_RC_OBJ "${CMAKE_CURRENT_BINARY_DIR}/app_icon_rc.o")
    add_custom_command(
        OUTPUT  "${APP_ICON_RC_OBJ}"
        COMMAND "${WINDRES_EXECUTABLE}" -O coff -i app_icon.rc -o "${APP_ICON_RC_OBJ}"
        DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/app_icon.rc" "${CMAKE_CURRENT_SOURCE_DIR}/assets/app.ico"
        WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/src"
        COMMENT "Compiling app icon resource"
    )
    set_source_files_properties("${APP_ICON_RC_OBJ}" PROPERTIES
        EXTERNAL_OBJECT TRUE GENERATED TRUE)
    set(APP_ICON_SOURCES "${APP_ICON_RC_OBJ}")
endif()

qt_add_executable(EchoBoxII
    src/main.cpp
    src/mainwindow.cpp
    src/mainwindow.h
    src/visualizer.cpp
    src/visualizer.h
    src/backgroundwidget.cpp
    src/backgroundwidget.h
    src/thememanager.cpp
    src/thememanager.h
    src/logo.h
    src/icons.h
    src/materialicons.h
    src/discordrpc.h
    src/discordrpc.cpp
    src/settingsdialog.h
    src/settingsdialog.cpp
    src/eqpercent.h
    src/volumerange.h
    src/waveformslider.h
    src/waveformslider.cpp
    src/waveformcache.h
    src/waveformcache.cpp
    src/libraryscanner.h
    src/libraryscanner.cpp
    src/audioengine.h
    src/audioengine.cpp
    src/microuter.h
    src/microuter.cpp
    src/micdeckdialog.h
    src/micdeckdialog.cpp
    src/windowsmediasession.h
    src/windowsmediasession.cpp
    ${APP_ICON_SOURCES}
)

add_custom_command(TARGET EchoBoxII POST_BUILD
    COMMAND "${CMAKE_COMMAND}" -E copy_directory
            "${CMAKE_CURRENT_SOURCE_DIR}/assets/app_icons"
            "$<TARGET_FILE_DIR:EchoBoxII>/app_icons"
    COMMENT "Copying application icon themes"
)

if(WIN32)
    add_executable(EchoBoxUpdater WIN32 src/updater_main.cpp)
    target_compile_features(EchoBoxUpdater PRIVATE cxx_std_17)
    target_link_libraries(EchoBoxUpdater PRIVATE shell32)
    if(MINGW)
        # The helper is copied to TEMP and must start without Qt/MinGW DLLs.
        target_link_options(EchoBoxUpdater PRIVATE
            -static -static-libgcc -static-libstdc++
            $<$<CONFIG:Release>:-s>)
    endif()
endif()

option(ECHOBOX_BUILD_VOLUME_SMOKE_TEST "Build the amplified volume smoke test" OFF)
if(ECHOBOX_BUILD_VOLUME_SMOKE_TEST)
    add_executable(EchoBoxVolumeSmoke tests/volume_smoke.cpp src/audioengine.cpp)
    target_include_directories(EchoBoxVolumeSmoke PRIVATE src)
    target_link_libraries(EchoBoxVolumeSmoke PRIVATE Qt6::Core Qt6::Multimedia)
endif()

option(ECHOBOX_BUILD_EQ_PERCENT_SMOKE_TEST "Build the equalizer percentage smoke test" OFF)
if(ECHOBOX_BUILD_EQ_PERCENT_SMOKE_TEST)
    add_executable(EchoBoxEqPercentSmoke tests/eq_percent_smoke.cpp src/audioengine.cpp)
    target_include_directories(EchoBoxEqPercentSmoke PRIVATE src)
    target_link_libraries(EchoBoxEqPercentSmoke PRIVATE Qt6::Core Qt6::Multimedia)
endif()

target_link_libraries(EchoBoxII PRIVATE
    Qt6::Core
    Qt6::Gui
    Qt6::Widgets
    Qt6::Multimedia
    Qt6::MultimediaWidgets
    Qt6::Network
)

if(MINGW)
    target_compile_options(EchoBoxII PRIVATE
        $<$<CONFIG:Release>:-ffunction-sections>
        $<$<CONFIG:Release>:-fdata-sections>)
    target_link_options(EchoBoxII PRIVATE
        $<$<CONFIG:Release>:-Wl,--gc-sections>
        $<$<CONFIG:Release>:-s>)
endif()

if(WIN32)
    target_link_libraries(EchoBoxII PRIVATE ole32 runtimeobject shell32 uuid)
endif()

target_compile_definitions(EchoBoxII PRIVATE
    ECHOBOX_VERSION="${PROJECT_VERSION}"
)

set_target_properties(EchoBoxII PROPERTIES
    WIN32_EXECUTABLE TRUE
    MACOSX_BUNDLE   TRUE
)

option(ECHOBOX_BUILD_MIC_ROUTE_SMOKE_TEST "Build the VB-CABLE routing smoke test" OFF)
if(ECHOBOX_BUILD_MIC_ROUTE_SMOKE_TEST)
    qt_add_executable(EchoBoxMicRouteSmoke
        tests/microuter_smoke.cpp
        src/microuter.cpp
        src/microuter.h
    )
    target_include_directories(EchoBoxMicRouteSmoke PRIVATE src)
    target_link_libraries(EchoBoxMicRouteSmoke PRIVATE
        Qt6::Core
        Qt6::Multimedia
        Qt6::Widgets
    )

endif()

option(ECHOBOX_BUILD_WINDOWS_MEDIA_SMOKE_TEST "Build the Windows media controls smoke test" OFF)
if(WIN32 AND ECHOBOX_BUILD_WINDOWS_MEDIA_SMOKE_TEST)
    qt_add_executable(EchoBoxWindowsMediaSmoke
        tests/windows_media_smoke.cpp
        src/windowsmediasession.cpp
        src/windowsmediasession.h
    )
    target_include_directories(EchoBoxWindowsMediaSmoke PRIVATE src)
    target_link_libraries(EchoBoxWindowsMediaSmoke PRIVATE
        Qt6::Core Qt6::Gui Qt6::Widgets ole32 runtimeobject uuid)
endif()
