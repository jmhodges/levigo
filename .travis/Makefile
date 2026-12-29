all: test

LEVELDB_VERSION ?= 1.23
SNAPPY_VERSION ?= 1.3.1

# LevelDB is built against snappy, so an install is specific to both versions.
PREFIX := $(PWD)/root/leveldb-$(LEVELDB_VERSION)-snappy-$(SNAPPY_VERSION)

# LevelDB's CMake build looks for snappy with the compiler's own search paths
# and quietly builds without it if it isn't there.
export CXXFLAGS ?= -I$(PREFIX)/include
export LDFLAGS ?= -L$(PREFIX)/lib
export CGO_CFLAGS ?= -I$(PREFIX)/include
export CGO_LDFLAGS ?= -L$(PREFIX)/lib -lsnappy
export GOPATH ?= $(PWD)/root/go
export LD_LIBRARY_PATH := $(PREFIX)/lib:$(LD_LIBRARY_PATH)

CMAKE_FLAGS := -DCMAKE_BUILD_TYPE=Release -DBUILD_SHARED_LIBS=ON \
	-DCMAKE_INSTALL_PREFIX=$(PREFIX) -DCMAKE_INSTALL_LIBDIR=lib

# The release tarballs leave out the git submodules, which are only needed for
# the libraries' own tests and benchmarks.
SNAPPY_FLAGS := -DSNAPPY_BUILD_TESTS=OFF -DSNAPPY_BUILD_BENCHMARKS=OFF
LEVELDB_FLAGS := -DLEVELDB_BUILD_TESTS=OFF -DLEVELDB_BUILD_BENCHMARKS=OFF

levigo: $(PREFIX)/LEVELDB_STAMP
	cd ../ && go build .
	cd ../ && go test -test.v=true .

archives root:
	mkdir -v $@

archives/snappy-$(SNAPPY_VERSION).tar.gz: | archives
	curl -fL -o $@ https://github.com/google/snappy/archive/refs/tags/$(SNAPPY_VERSION).tar.gz

archives/leveldb-$(LEVELDB_VERSION).tar.gz: | archives
	curl -fL -o $@ https://github.com/google/leveldb/archive/refs/tags/$(LEVELDB_VERSION).tar.gz

$(PREFIX)/SNAPPY_STAMP: archives/snappy-$(SNAPPY_VERSION).tar.gz | root
	tar xzf $< -C root
	cmake -S root/snappy-$(SNAPPY_VERSION) -B root/snappy-$(SNAPPY_VERSION)/build $(CMAKE_FLAGS) $(SNAPPY_FLAGS)
	$(MAKE) -C root/snappy-$(SNAPPY_VERSION)/build install
	touch $@

$(PREFIX)/LEVELDB_STAMP: archives/leveldb-$(LEVELDB_VERSION).tar.gz $(PREFIX)/SNAPPY_STAMP
	tar xzf $< -C root
	cmake -S root/leveldb-$(LEVELDB_VERSION) -B root/leveldb-$(LEVELDB_VERSION)/build $(CMAKE_FLAGS) $(LEVELDB_FLAGS)
	$(MAKE) -C root/leveldb-$(LEVELDB_VERSION)/build install
	touch $@

test: levigo

clean:
	-rm -rf archives
	-rm -rf root

.PHONY: all levigo test clean
