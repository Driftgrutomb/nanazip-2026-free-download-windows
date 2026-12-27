project('nanazip_2026', 'c', version : '7.0.1935.0', default_options : ['c_std=c11', 'warning_level=2'])

c = meson.get_compiler('c')
deps = [dependency('threads'), dependency('m')]

executable('nanazip_2026', 'bin/main.c', 'src/playlist.c', 'src/events.c', dependencies : deps, install : true)
