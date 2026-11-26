# CMake equivalent of include/meson.build

set(fuse_headers fuse.h fuse_common.h fuse_lowlevel.h
                 fuse_opt.h cuse_lowlevel.h fuse_log.h
                 fuse_daemonize.h)

if(HAVE_SERVICEMOUNT)
    list(APPEND fuse_headers fuse_service.h)
endif()

# meson: install_headers(), plus install_data(..., install_tag: 'headers'),
# so `cmake --install <build> --component headers` installs only the headers,
# like `meson install --tags headers`
install(FILES ${fuse_headers}
        DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}/fuse3
        COMPONENT headers)
