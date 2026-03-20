cmake_minimum_required(VERSION 3.22)

# current version is 1.83 but has not been released for years
project(ImGuizmo LANGUAGES CXX VERSION 1.84)

include(cmake/get-jrl-cmakemodules.cmake)
jrl_configure_defaults()

jrl_find_package(imgui REQUIRED)

set(imguizmo_SRC
   GraphEditor.cpp
   ImSequencer.cpp
   ImGuizmo.cpp
   ImCurveEdit.cpp
   ImGradient.cpp
# ./example/imgui_demo.cpp
# ./example/imgui_tables.cpp
# ./example/imgui_draw.cpp
# ./example/main.cpp
# ./example/imgui_widgets.cpp
# ./example/imgui.cpp
)

set(imguizmo_HDR
   GraphEditor.h
   ImGradient.h
   ImCurveEdit.h
   ImGuizmo.h
   vcpkg-example/ImApp.h
   ImZoomSlider.h
   ImLightRig.h
   ImSequencer.h
)
#./example/imgui.h
#./example/imstb_truetype.h
#./example/imconfig.h
#./example/imgui_internal.h
#./example/imstb_rectpack.h
#./example/ImApp.h
#./example/imstb_textedit.h
#./example/stb_image.h

add_library(${PROJECT_NAME} SHARED ${imguizmo_SRC} ${imguizmo_SRC})
target_link_libraries(${PROJECT_NAME} PUBLIC imgui::imgui)

target_include_directories(${PROJECT_NAME}
  PUBLIC "$<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/>"
  "$<INSTALL_INTERFACE:include>")

jrl_target_headers(${PROJECT_NAME} PUBLIC HEADERS ${imguizmo_HDR})

jrl_add_export_component(NAME ${PROJECT_NAME} TARGETS ${PROJECT_NAME})

#### Exporting targets and installing ####
jrl_export_package()

jrl_print_dependencies_summary()
jrl_print_options_summary()
