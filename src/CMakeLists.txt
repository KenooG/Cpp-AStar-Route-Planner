
set(project_BIN OSM_A_star_search)


file(GLOB project_SRCS *.cpp *.h)


include_directories(/usr/local/include/io2d)
link_directories(/usr/local/lib)


add_executable(${project_BIN} ${project_SRCS})


target_link_libraries(${project_BIN}
    io2d
    pugixml
    cairo
    GraphicsMagick
)


add_library(route_planner OBJECT route_planner.cpp model.cpp route_model.cpp)
target_include_directories(route_planner PRIVATE ../thirdparty/pugixml/src)

if( ${CMAKE_SYSTEM_NAME} MATCHES "Linux" )
    target_link_libraries(${project_BIN} PUBLIC pthread)
endif()

if(MSVC)
    target_compile_options(${project_BIN} PUBLIC /D_SILENCE_CXX17_ALLOCATOR_VOID_DEPRECATION_WARNING /wd4459)
endif()