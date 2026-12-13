# ESP3DLib 3.x include anchor

ESP3DLib 3.x finds Marlin with a fixed relative include in `esp3dlib_config.h`:

    #include "../../../../../Marlin/src/inc/MarlinConfig.h"

That only works when the library sits in `.pio/libdeps/<env>/ESP3DLib/src`.
Marlin installs feature libraries one level deeper, in `.pio/libdeps/_marlin/<env>/`
(see `common-dependencies.py`), so the path lands in `.pio/Marlin/src` and fails.

This folder is exactly five levels below the project root, and `ini/features.ini`
adds it with `-iquote` (under `HAS_ESP32_WIFI`). GCC then resolves
`../../../../../Marlin/src/...` from here to the real `Marlin/src`.

Keep this folder (and this file, so git keeps the folder) at this depth.
