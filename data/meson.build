if get_option('bundle_plugins').length() > 0
    lpm_exe = find_program('lpm')
    lpm_arch = []
    if meson.is_cross_build()
        lpm_arch = ['--arch', host_machine.cpu_family() + '-' + host_machine.system()]
    endif
    
    plugin_bundle = custom_target(
        'lpm_plugins',
        input: 'meson.build',
        output: [lpm_userdir, 'lpm_cache'],
        command: [
            lpm_exe,
            lpm_arch,
            '--reinstall',
            '--datadir', meson.project_source_root() / 'data',
            '--userdir', '@OUTPUT0@',
            '--cachedir', '@OUTPUT1@',
            '--assume-yes',
            '--mod-version=4',
            '--repository=https://github.com/lite-xl/lite-xl-plugin-manager.git:3.0',
            'install',
            get_option('bundle_plugins'),
        ],
        install: true,
        install_dir: [lpm_install_dir, false],
        build_by_default: true,
    )
endif
