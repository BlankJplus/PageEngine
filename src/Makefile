LIB=PageEngine
NINJA=-DCMAKE_MAKE_PROGRAM=$(shell which ninja)
COMPILER=-DCMAKE_C_COMPILER=$(shell which gcc)
CONFIG=cmake --preset=vcpkg
BUILD=cmake --build build

all:	${LIB}
	${BUILD}

${LIB}:
	${CONFIG} ${NINJA} ${COMPILER}

rm:
	rm -r build