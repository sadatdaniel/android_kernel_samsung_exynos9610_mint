ccflags-y += -O3
# The GCC-only fast loop lost a label when it was imported and was never built or
# tested here. Use the code path that clang builds use.
ccflags-y += -DLZ4_FAST_DEC_LOOP=0

obj-$(CONFIG_LZ4_COMPRESS) += lz4_compress.o
obj-$(CONFIG_LZ4HC_COMPRESS) += lz4hc_compress.o
obj-$(CONFIG_LZ4_DECOMPRESS) += lz4_decompress.o

obj-$(CONFIG_ARM64) += $(addprefix lz4armv8/, lz4accel.o lz4armv8.o)
