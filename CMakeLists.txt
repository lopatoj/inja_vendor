cmake_minimum_required(VERSION 3.10)
project(inja_vendor)

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_vendor_package REQUIRED)

find_package(inja 2.0 QUIET)

ament_vendor(inja_vendor
  SATISFIED ${inja_FOUND}
  VCS_URL https://github.com/pantor/inja
  VCS_VERSION v3.5.0
)

ament_package()
