if(CONFIG_ZMK_FATAL_AUTO_REBOOT)
  target_sources(app PRIVATE src/fatal_auto_reboot.c)
endif()
