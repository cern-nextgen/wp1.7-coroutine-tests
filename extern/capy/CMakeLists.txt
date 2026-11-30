cmake_minimum_required(VERSION 3.25)
include(FetchContent)

# Tell the user what's happening.
message(STATUS "Building capy as part of the CoroutineTests project")

# Declare where to get capy from.
set(COROUTINETESTS_CAPY_SOURCE
    "GIT_REPOSITORY;https://github.com/cppalliance/capy.git;GIT_TAG;0e78c3bc6a590f28cec977d17df4c3b9d98831f4c;GIT_SHALLOW;TRUE"
    CACHE STRING "Source for capy, when built as part of this project")

mark_as_advanced(COROUTINETESTS_CAPY_SOURCE)
FetchContent_Declare(capy SYSTEM ${COROUTINETESTS_CAPY_SOURCE})

# Turn off build tests, examples, and docs.
set(BOOST_CAPY_BUILD_TESTS FALSE)
set(BOOST_CAPY_BUILD_EXAMPLES FALSE)
set(BOOST_CAPY_BUILD_BENCH FALSE)
set(BOOST_CAPY_MRDOCS_BUILD FALSE)

# Get it into the current directory.
FetchContent_MakeAvailable(capy)
