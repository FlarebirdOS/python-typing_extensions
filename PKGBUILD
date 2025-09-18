pkgname=python-typing_extensions
pkgver=4.15.0
pkgrel=1
pkgdesc="Backported and Experimental Type Hints for Python 3.8+"
arch=('x86_64')
url="https://github.com/python/typing_extensions"
license=('Python-2.0.1')
depends=('python')
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
)
source=(https://github.com/python/typing_extensions/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(40e4fd945fb070e470976538741ee85add33de5e8ab2f1583e9e264d8386916b)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --skip-dependency-check --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
