project('graph-databases', version: '20210214.2', meson_version: '>=1.13.0')

python = import('python').find_installation(pure: true)
python.install_sources(
  'src/graph_databases/__init__.py',
  subdir: 'graph_databases',
)
install_subdir(
  'src/graph_databases/data',
  install_dir: python.get_install_dir() / 'graph_databases',
  exclude_directories: ['__pycache__'],
)
