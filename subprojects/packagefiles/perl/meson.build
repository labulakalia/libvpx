project('strawberryperl', 'c', license: ' Artistic-1.0-Perl OR GPL-1.0-or-later')

perl_exe = find_program('perl',
	dirs: [meson.current_source_dir() / 'perl' / 'bin'],
	required: true
)

meson.override_find_program('perl_windows_exe', perl_exe)

warning('''Meson does not override scripts\' interpreter to a wrap provided program.
To use Perl, please add @0@/perl/bin to the PATH, then try configuring again.'''.format(meson.project_source_root()))
