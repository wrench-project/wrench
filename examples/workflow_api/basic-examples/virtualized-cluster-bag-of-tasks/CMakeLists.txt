
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Add source to this project's executable.
add_executable(wrench-example-virtualized-cluster-bag-of-tasks
        EXCLUDE_FROM_ALL
        ./TwoTasksAtATimeVirtualizedClusterWMS.h
        ./TwoTasksAtATimeVirtualizedClusterWMS.cpp
        ./VirtualizedClusterBagOfTasks.cpp)

add_custom_target(
        wrench-example-virtualized-cluster-bag-of-tasks-platform-file
        COMMAND /bin/sh -c "if [ '${CMAKE_CURRENT_SOURCE_DIR}' != '${CMAKE_CURRENT_BINARY_DIR}' ]; then /bin/cp -f ${CMAKE_CURRENT_SOURCE_DIR}/four_hosts.xml ${CMAKE_CURRENT_BINARY_DIR}/four_hosts.xml ; fi ;"
        VERBATIM
)

add_dependencies(examples wrench-example-virtualized-cluster-bag-of-tasks)
add_dependencies(wrench-example-virtualized-cluster-bag-of-tasks wrench-example-virtualized-cluster-bag-of-tasks-platform-file)

if (ENABLE_BATSCHED)
    target_link_libraries(wrench-example-virtualized-cluster-bag-of-tasks
            wrench
            ${SimGrid_LIBRARY}
	    ${FSMOD_LIBRARY}
            ${Boost_LIBRARIES}
            ${ZMQ_LIBRARY}
            )
else()
    target_link_libraries(wrench-example-virtualized-cluster-bag-of-tasks
            wrench
            ${SimGrid_LIBRARY}
	    ${FSMOD_LIBRARY}
            ${Boost_LIBRARIES}
            )
endif()
