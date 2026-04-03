cmake_minimum_required(VERSION 3.25)
project(biggerprint LANGUAGES CSharp)
add_subdirectory(biggerprint)
set_property(DIRECTORY PROPERTY VS_STARTUP_PROJECT biggerprint)
