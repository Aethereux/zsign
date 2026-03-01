export TARGET = iphone:clang:latest:9.0
export ARCHS = arm64

include $(THEOS)/makefiles/common.mk

TOOL_NAME = zsign

zsign_FILES = $(wildcard ../../src/*.cpp) $(wildcard ../../src/common/*.cpp)
zsign_FILES += $(wildcard ../../SSZipArchive/minizip/*.c)

zsign_CCFLAGS = -std=c++11 -O3 -DUSE_MINIZIP_NG -DHAVE_ZLIB -DHAVE_WZAES -I../../src -I../../src/common -I../../SSZipArchive/minizip
zsign_CCFLAGS += -F../../OpenSSL.xcframework/ios-arm64 -I../../OpenSSL.xcframework/ios-arm64/OpenSSL.framework/Headers
zsign_CCFLAGS += -fno-modules -Wno-error=unused-variable -Wno-error=unused-function

zsign_CFLAGS = -O3 -DHAVE_ZLIB -DHAVE_WZAES -I../../SSZipArchive/minizip -fno-modules -Wno-error=unused-variable -Wno-error=unused-function -Wno-implicit-function-declaration -Wno-deprecated-declarations
zsign_CFLAGS += -F../../OpenSSL.xcframework/ios-arm64 -I../../OpenSSL.xcframework/ios-arm64/OpenSSL.framework/Headers

zsign_LDFLAGS = -F../../OpenSSL.xcframework/ios-arm64 -framework OpenSSL -framework Security -framework CoreFoundation -lz -liconv

include $(THEOS_MAKE_PATH)/tool.mk

internal-stage::
	@mkdir -p $(THEOS_PROJECT_DIR)/output
	@cp $(THEOS_OBJ_DIR)/$(TOOL_NAME) $(THEOS_PROJECT_DIR)/output/
	@echo "==> Copied $(TOOL_NAME) to output directory."
