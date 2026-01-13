add_executable(shplusplus
    main.cc
)

target_compile_features(shplusplus PRIVATE cxx_std_20)

target_link_libraries(shplusplus PRIVATE project_warnings)
