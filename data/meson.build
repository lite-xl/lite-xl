if get_option('bundle_plugins').length() > 0
    lpm_exe = find_program('lpm')
    lpm_arch = []
    lpm_dirs = [
        '--configdir', meson.current_build_dir() / 'lpm_config',
        '--cachedir', meson.current_build_dir() / 'lpm_cache',
    ]
    run_command(
        lpm_exe, lpm_dirs, '--assume-yes', 'init',
        'https://github.com/lite-xl/lite-xl-plugins.git:master',
        'https://github.com/lite-xl/lite-xl-colors.git:master',
        check: true,
    )
    if meson.is_cross_build()
        lpm_arch = ['--arch', host_machine.cpu_family() + '-' + host_machine.system()]
    endif
    
    plugin_bundle = custom_target(
        'lpm_plugins',
        input: 'meson.build',
        output: lpm_userdir,
        command: [
            lpm_exe,
            lpm_arch,
            '--datadir', meson.project_source_root() / 'data',
            '--userdir', '@OUTPUT@',
            lpm_dirs,
            '--reinstall',
            '--assume-yes',
            '--mod-version=3',
            '--mask=language_yuescript', # this plugin is hosted on codeberg and it ratelimits our CI
            'install',
            get_option('bundle_plugins'),
        ],
        install: true,
        install_dir: lpm_install_dir,
        build_by_default: true,
    )
endif
