cmake_minimum_required(VERSION 3.17...3.31 FATAL_ERROR)


include(cmake/GitVersion.cmake)
version_from_git(ROBAST LOG)
project(
    ROBAST
    VERSION ${ROBAST_GIT_VERSION}
    DESCRIPTION "ROOT-Based Simulator for Ray Tracing (ROBAST)"
    LANGUAGES CXX
)

# shared libraries by default but allow users to choose
option(BUILD_SHARED_LIBS "Build using shared libraries" ON)

include(GNUInstallDirs)
include(cmake/RPATHHandling.cmake)
include(cmake/BuildType.cmake)
include(cmake/Coverage.cmake)

find_package(ROOT CONFIG REQUIRED)

add_library(ROBAST)
add_library(ROBAST::ROBAST ALIAS ROBAST)
install(TARGETS ROBAST EXPORT ROBASTTargets)

add_subdirectory(src)
target_include_directories(
    ROBAST PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

target_link_libraries(ROBAST PUBLIC
    ROOT::Core
    ROOT::Geom
    ROOT::GeomPainter
    ROOT::Physics
    ROOT::Graf
    ROOT::Graf3d
)

# all headers that contain a ClassDef need to be included here
root_generate_dictionary(
    G__ROBAST
    include/ACauchyFormula.h
    include/ABorderSurfaceCondition.h
    include/AMirror.h
    include/AGeoBezierPcon.h
    include/ALens.h
    include/AGeoAsphericDisk.h
    include/AGlassCatalog.h
    include/AFocalSurface.h
    include/AGeoWinstonConePoly.h
    include/AFilmetrixDotCom.h
    include/AGeoWinstonCone2D.h
    include/ACorsikaIACTRunHeader.h
    include/AGeoBezierPgon.h
    include/ACorsikaIACTFile.h
    include/ARay.h
    include/ASellmeierFormula.h
    include/AOpticsManager.h
    include/ACorsikaIACTEventHeader.h
    include/ARefractiveIndex.h
    include/AOpticalComponent.h
    include/AMultilayer.h
    include/ARayShooter.h
    include/ASchottFormula.h
    include/AMixedRefractiveIndex.h
    include/AObscuration.h
    include/ARayArray.h
    include/ARefractiveIndexDotInfo.h
    MODULE ROBAST LINKDEF include/LinkDef.h
)

# install headers, this is relatively simple since we use a project structure
install(DIRECTORY include/ DESTINATION ${CMAKE_INSTALL_INCLUDEDIR})

# Creating the export files, so other projects can use this project via `find_package`

# provide version information
include(CMakePackageConfigHelpers)
write_basic_package_version_file(
    ROBASTConfigVersion.cmake
    VERSION ${PACKAGE_VERSION}
    COMPATIBILITY SameMajorVersion
)

# create the file describing all targets exported by this project
install(
    EXPORT ROBASTTargets
    FILE ROBASTTargets.cmake
    NAMESPACE ROBAST::
    DESTINATION ${CMAKE_INSTALL_DATADIR}/cmake/ROBAST
)

# install the main Config file and the ConfigVersion file
install(
    FILES "ROBASTConfig.cmake" "${CMAKE_CURRENT_BINARY_DIR}/ROBASTConfigVersion.cmake"
    DESTINATION ${CMAKE_INSTALL_DATADIR}/cmake/ROBAST
)

# Packaging. Ignore a potential build directory inside the source directory when building tar balls with cpack
file(RELATIVE_PATH BUILD_DIR_RELATIV ${CMAKE_CURRENT_SOURCE_DIR} ${CMAKE_BINARY_DIR})
message(STATUS "Relative location of build dir: ${BUILD_DIR_RELATIV}")
set(CPACK_VERBATIM_VARIABLES ON)
set(CPACK_SOURCE_IGNORE_FILES "/${BUILD_DIR_RELATIV}/" "\\.git/" "\\.cache" "\\.tags")
include(CPack)
