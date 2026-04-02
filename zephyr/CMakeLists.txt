if(CONFIG_LEPTON)

add_library(lepton_sdk STATIC)
target_link_libraries(lepton_sdk PUBLIC zephyr_interface)

set(SOURCES
	../lepton_sdk/LEPTON_AGC.c
	../lepton_sdk/LEPTON_CFG.c
	../lepton_sdk/LEPTON_I2C_Protocol.c
	../lepton_sdk/LEPTON_I2C_Service.c
	#../lepton_sdk/LEPTON_OEM.c
	../lepton_sdk/LEPTON_RAD.c
	../lepton_sdk/LEPTON_SDK.c
	../lepton_sdk/LEPTON_SYS.c
	../lepton_sdk/LEPTON_VID.c
	../lepton_sdk/crc16fast.c

	../lepton_vospi_lib/lepton_vospi_funcs.c
)

set(ZEPHYR_SOURCES
	./drivers/video/lepton35.c
	./drivers/video/zephyr_i2c.c
)


zephyr_include_directories(
		../lepton_sdk/
		../lepton_vospi_lib/
		../lepton_control/
)

target_sources(lepton_sdk PRIVATE
	${SOURCES}
#	${ZEPHYR_SOURCES}
	)


else()
	#TODO: remove
message(FATAL_ERROR "lepton not enabled")

endif(CONFIG_LEPTON)
