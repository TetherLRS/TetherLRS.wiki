# Building from Source

The repository has the firmware in `firmware/` (`src/common`, `src/rx` and `src/tx`) and the tool in
`tool/`. GitHub Actions builds everything on every push and makes the release from a `v*` tag; building locally is
optional.

```
git clone --recursive https://github.com/TetherLRS/TetherLRS.git
```

## Firmware, ESP

With [PlatformIO](https://platformio.org):

```
cd firmware
python run_setup.py -m             # the MAVLink library
pio run -e rx-bayck-ur500          # one build; every env is in platformio*.ini
test/run_tests.sh                  # host tests, g++
```

Env names: `rx-<board>` is the receiver build, `tx-<board>` the ground radio build of the same board,
`tx-elrs-mod-<module>` a Tx module.

## Firmware, STM32

With arm-none-eabi-gcc (13.2) on the PATH and Python with empy 3.3.4, pexpect and dronecan:

```
cd firmware
python run_setup.py -m -d          # the MAVLink and DroneCAN libraries
python tools/build_stm32.py        # every board
python tools/build_stm32.py matek  # or only those with matek in their name
```

The images land in `firmware/tools/build/firmware/`, the ELF files for a debugger in `firmware/tools/build/obj/`.

A new STM32 board is a file with its pins in `src/common/hal/stm32/`, its radio and bands in `src/common/hal/device_conf.h`,
and a line in the list of `tools/build_stm32.py`. ST's drivers and startup code are used as ST made them, from
`tools/st-drivers`.

## The generated ExpressLRS builds

The builds for ExpressLRS hardware are generated from the `firmware/elrs-targets` submodule (ExpressLRS/targets):

- `tools/tetherlrs_gen_elrs.py`: a hal and an env for every receiver and Tx module no hand-written hal covers;
- `tools/tetherlrs_tx_envs.py`: every receiver also as ground radio;
- `tools/tetherlrs_elrs_products.py`: the table that tells the tool which build fits which ExpressLRS product.

Run them in that order after updating the submodule; `--check` says whether the files are up to date, and CI checks it.

## The tool

```
cd tool
npm ci
npm run tauri dev     # desktop app
npm run dev           # web app, http://localhost:1420
npx vitest run        # tests
```

The desktop app needs Rust (Tauri 2).
