Recommended cmake flags, for fast building during developement: \
-DCMAKE_BUILD_TYPE=Debug \
-DLLVM_EXPERIMENTAL_TARGETS_TO_BUILD=PICMid \
-DLLVM_DEFAULT_TARGET_TRIPLE=picmid-DLLVM_ENABLE_ASSERTIONS=OFF \
-DLLVM_CCACHE_BUILD=ON Install ccache and increase cache size. This increases build speed when changing branches. \
-DLLVM_OPTIMIZED_TABLEGEN=ON \
-DBUILD_SHARED_LIBS=ON Significant improves performance. \
-DLLVM_BUILD_TESTS=OFF Can be turned on for tests. \
-DLLVM_TARGETS_TO_BUILD="clang" Clang can be removed when target registration is fully working. \
-DLLVM_PARALLEL_LINK_JOBS=4 Increase depending on your hardware. \
-B build -G Ninja -S llvm

