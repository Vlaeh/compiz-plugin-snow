cmake_minimum_required (VERSION 3.17)

project (snow C CXX)

find_package(Compiz REQUIRED)
find_package(OpenGL REQUIRED)

include (CompizPlugin)
compiz_plugin (snow PLUGINDEPS opengl composite)

target_link_libraries(snow OpenGL::GL)
