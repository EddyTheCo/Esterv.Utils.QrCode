set(OpenCV_COMPONENTS core imgproc objdetect)
set(OpenCV_RELEASE
    "v5.1.0"
    CACHE STRING "install-OpenCV-action release to download, or latest")

find_package(OpenCV COMPONENTS ${OpenCV_COMPONENTS})

if(NOT OpenCV_FOUND AND OpenCV_DOWNLOAD)
  if(OpenCV_RELEASE STREQUAL "latest")
    set(releaseurl
        "https://github.com/EddyTheCo/install-OpenCV-action/releases/latest/download"
    )
  else()
    set(releaseurl
        "https://github.com/EddyTheCo/install-OpenCV-action/releases/download/${OpenCV_RELEASE}"
    )
  endif()
  set(builturl "${releaseurl}/OpenCV-ubuntu-latest-wasm_false-android_none.tar")
  if(WIN32)
    set(builturl
        "${releaseurl}/OpenCV-windows-latest-wasm_false-android_none.tar")
  endif(WIN32)
  if(APPLE)
    set(builturl "${releaseurl}/OpenCV-macos-latest-wasm_false-android_none.tar")
  endif(APPLE)
  if(EMSCRIPTEN)
    set(builturl "${releaseurl}/OpenCV-ubuntu-latest-wasm_true-android_none.tar")
  endif(EMSCRIPTEN)
  if(ANDROID)
    set(builturl
        "${releaseurl}/OpenCV-ubuntu-latest-wasm_false-android_${ANDROID_ABI}.tar"
    )
  endif(ANDROID)
  FetchContent_Declare(
    OpenCV
    DOWNLOAD_EXTRACT_TIMESTAMP true
    URL ${builturl})
  FetchContent_GetProperties(OpenCV)
  if(NOT OpenCV_POPULATED)
    message(
      STATUS
        "OpenCV prebuilt will be downloaded from ${builturl} if not found on the system"
    )
    FetchContent_Populate(OpenCV)
    message(STATUS "OpenCV is installed in ${opencv_SOURCE_DIR}")
    find_package(
      OpenCV
      COMPONENTS
      ${OpenCV_COMPONENTS}
      PATHS
      ${opencv_SOURCE_DIR}/lib/cmake/opencv5
      ${opencv_SOURCE_DIR}/lib/cmake/opencv4
      ${opencv_SOURCE_DIR}/sdk/native/jni
      ${opencv_SOURCE_DIR}
      NO_DEFAULT_PATH)
  endif()
  if(OpenCV_FOUND
     AND NOT ANDROID
     AND NOT EMSCRIPTEN)
    install(
      IMPORTED_RUNTIME_ARTIFACTS
      ${OpenCV_LIBS}
      DESTINATION
      ${CMAKE_INSTALL_LIBDIR}
      COMPONENT
      OpenCV-dep
      RUNTIME
      COMPONENT
      OpenCV-dep)
  endif()
endif()

if(OpenCV_FOUND)
  add_library(QrDec src/qrcode_dec.cpp include/esterv/utils/qrcode_dec.hpp)

  add_library(Esterv::QrDec ALIAS QrDec)
  set_target_properties(QrDec PROPERTIES VERSION ${VERSION} SOVERSION
                                                            ${VERSION_MAJOR})
  target_include_directories(QrDec
                             PUBLIC $<BUILD_INTERFACE:${OpenCV_INCLUDE_DIRS}>)
  target_link_libraries(QrDec PUBLIC ${OpenCV_LIBS})

  target_include_directories(
    QrDec PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
                 "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>")
  install(
    TARGETS QrDec
    EXPORT ${PROJECT_NAME}-config
    COMPONENT EstervQrDec
    ARCHIVE COMPONENT ${PROJECT_NAME}-dev)
  install(
    DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}/include/
    DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
    COMPONENT ${PROJECT_NAME}-dev)
else()
  message(STATUS "The QRCODE decoding library will not be built")
endif(OpenCV_FOUND)
