# SPDX-License-Identifier: AGPL-3.0

#    -----------------------------------------------------
#    Copyright © 2024, 2025, 2026  Pellegrino Prevete
#
#    All rights reserved
#    -----------------------------------------------------
#
#    This program is free software: you can redistribute
#    it and/or modify it under the terms of the
#    GNU Affero General Public License as published by
#    the Free Software Foundation, either version 3 of
#    the License, or (at your option) any later version.
#
#    This program is distributed in the hope that it
#    will be useful, but WITHOUT ANY WARRANTY;
#    without even the implied warranty of
#    MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
#    See the GNU Affero General Public License for
#    more details.
#
#    You should have received a copy of the
#    GNU Affero General Public License
#    along with this program.
#    If not, see <https://www.gnu.org/licenses/>.

# Maintainers:
#   Truocolo
#     <truocolo@aol.com>
#     <truocolo@0x6E5163fC4BFc1511Dbe06bB605cc14a3e462332b>
#   Pellegrino Prevete (dvorak)
#     <pellegrinoprevete@gmail.com>
#     <dvorak@0x87003Bd6C074C713783df04f36517451fF34CBEf>

# shellcheck disable=SC2034
_module="iop"
_platform="ps2"
_target="mipsel-${_platform}"
_base="toolchain"
pkgname="${_platform}-${_module}"
pkgver=1.0
_pkgver="v${pkgver}"
pkgrel=1
_pkgdesc=(
  "IOP compiler used in the creation of homebrew software "
  "for the Sony PlayStation® 2 videogame system."
)
pkgdesc="${_pkgdesc[*]}"
arch=(
  "any"
  # 'x86_64'
)
license=('BSD')
_github="https://github.com/ps2dev"
_local="ssh://git@127.0.0.1:/home/git"
url="${_github}/${_platform}${_base}-${_module}"
depends=(
  "${_target}-"{"irx","elf"}"-gcc-stage1"
)
_ps2_toolchain_optdepends=(
  "${_platform}-toolchain:"
    "Most probable reason you"
    "are interacting with PlayStation 2"
    "IOP."
)
optdepends=(
  "${_ps2_toolchain_optdepends[*]}"
)

build() {
  echo \
    "metapackage"
}

# shellcheck disable=SC2154
package() {
  echo \
    "metapackage"
}
