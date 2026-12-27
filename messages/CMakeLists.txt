find_program(GENRB genrb REQUIRED)
find_program(PKGDATA pkgdata REQUIRED)
find_program(LIBTOOL libtool REQUIRED)

set(RESOURCES
    libbin_mkaltfs_dat.la
    libbin_altfsck_dat.la
    libbin_altfsindextool_dat.la
    libbin_altfs_dat.la
    libkmi_simple_dat.la
    libkmi_flatfile_dat.la
    libtape_generic_file_dat.la
    libtape_generic_itdtimg_dat.la
    libtape_linux_sg_dat.la
    libiosched_fcfs_dat.la
    libiosched_unified_dat.la
    liblc_dat.la
    liblg_dat.la
    libli_dat.la
    liblb_dat.la
    liblp_dat.la
    liblf_dat.la
    liblj_dat.la
    liblx_dat.la
    libei_dat.la
    libed_dat.la
    libtape_common_dat.la
)

set(GENERATED_LIBS)

foreach(resource IN LISTS RESOURCES)
    add_custom_command(
        OUTPUT "${CMAKE_CURRENT_BINARY_DIR}/${resource}"

        COMMAND ${CMAKE_COMMAND} -E env
            "GENRB=${GENRB}"
            "PKGDATA=${PKGDATA}"
            "LIBTOOL=${LIBTOOL}"
            "CC=${CMAKE_C_COMPILER}"
            sh "${CMAKE_CURRENT_SOURCE_DIR}/make_message_src.sh"
                "${resource}"

        WORKING_DIRECTORY "${CMAKE_CURRENT_BINARY_DIR}"

        DEPENDS
            "${CMAKE_CURRENT_SOURCE_DIR}/make_message_src.sh"

        VERBATIM
    )

    list(APPEND GENERATED_LIBS
        "${CMAKE_CURRENT_BINARY_DIR}/${resource}"
    )
endforeach()

set(GENERATED_ARCHIVES)

foreach(resource IN LISTS RESOURCES)
    string(REGEX REPLACE "^lib" "" archive "${resource}")
    string(REGEX REPLACE "\\.la$" ".a" archive "${archive}")

    list(APPEND GENERATED_ARCHIVES
        "${CMAKE_CURRENT_BINARY_DIR}/.libs/lib${archive}"
    )
endforeach()

link_directories("${CMAKE_CURRENT_BINARY_DIR}/.libs")
link_libraries(${GENERATED_ARCHIVES})