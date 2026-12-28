pkgname=en-croissant-custom
pkgver=0.16.2
pkgrel=1
pkgdesc="Modern chess GUI and analysis tool (built for AMD Zen 2)"
arch=('x86_64')
url="https://github.com/franciscoBSalgueiro/en-croissant"
license=('GPL-3.0-only')
depends=(
  'bzip2'
  'cairo'
  'gdk-pixbuf2'
  'glib2'
  'glibc'
  'gst-plugins-good'
  'gtk3'
  'hicolor-icon-theme'
  'libgcc'
  'libsoup3'
  'openssl'
  'sqlite'
  'webkit2gtk-4.1'
)
makedepends=(
  'cargo'
  'clang'
  'cmake'
  'git'
  'lld'
  'nvm'
  'pnpm'
  'python'
)
optdepends=(
  'stockfish: chess engine integrated via Engines > Add New > Local'
)
options=('!strip' '!lto')
provides=('en-croissant')
conflicts=('en-croissant' 'en-croissant-bin')
source=("${pkgname}-${pkgver}.tar.gz::${url}/archive/refs/tags/v${pkgver}.tar.gz")
sha256sums=('SKIP')

prepare() {
  cd "en-croissant-${pkgver}"
  export NVM_DIR="$srcdir/.nvm"
  source /usr/share/nvm/init-nvm.sh
  nvm install --lts
  pnpm install --frozen-lockfile --ignore-scripts
}

build() {
  cd "en-croissant-${pkgver}"
  export NVM_DIR="$srcdir/.nvm"
  source /usr/share/nvm/init-nvm.sh

  # Authenticate GitHub API requests inside prepare-aix-extension.mjs (avoids 403 rate limit)
  export GITHUB_TOKEN="${GITHUB_TOKEN:-$GH_TOKEN}"
  export GH_TOKEN="${GH_TOKEN:-$GITHUB_TOKEN}"

  # Explicitly set target so RUSTFLAGS (znver2) applies ONLY to the final binary,
  # NOT to proc-macros/build scripts executed on the GitHub Actions runner CPU.
  export CARGO_BUILD_TARGET="x86_64-unknown-linux-gnu"
  export CFLAGS="-march=znver2 -mtune=znver2 -O3 -pipe"
  export CXXFLAGS="-march=znver2 -mtune=znver2 -O3 -pipe"
  export RUSTFLAGS="-C target-cpu=znver2 -C opt-level=3 -C link-arg=-fuse-ld=lld -C link-arg=-Wl,--no-as-needed"

  # Ensure Cargo links sqlite3 & duckdb cleanly
  export LIBSQLITE3_SYS_USE_PKG_CONFIG=1
  export DUCKDB_NO_PKG_CONFIG=1

  pnpm tauri build --no-bundle --target x86_64-unknown-linux-gnu
}

package() {
  cd "en-croissant-${pkgver}"
  install -Dm755 "src-tauri/target/x86_64-unknown-linux-gnu/release/en-croissant" "${pkgdir}/usr/bin/en-croissant"

  # Install the aixchess DuckDB extension so MillionBase and .duckdb files load
  local ext
  ext=$(find "src-tauri" -name "aixchess.duckdb_extension" -type f | head -n 1)
  if [ -n "$ext" ]; then
    install -Dm755 "$ext" "${pkgdir}/usr/libexec/en-croissant/aixchess.duckdb_extension"
  else
    echo "WARNING: aixchess.duckdb_extension not found in src-tauri/" >&2
    return 1
  fi

  if [ -f "src-tauri/icons/128x128.png" ]; then
    install -Dm644 "src-tauri/icons/128x128.png" "${pkgdir}/usr/share/icons/hicolor/128x128/apps/en-croissant.png"
  fi
  install -Dm644 /dev/stdin "${pkgdir}/usr/share/applications/en-croissant.desktop" <<EOF
[Desktop Entry]
Name=En Croissant
Comment=Modern chess GUI and analysis tool
Exec=en-croissant %u
Icon=en-croissant
Terminal=false
Type=Application
Categories=Game;BoardGame;
MimeType=x-scheme-handler/encroissant;
EOF
}
