This document provides assistance with managing several complex development tasks associated with Chip-Gr8 as well as any other information which is not user facing, but needs to be tracked by developers.

## Changing the Chip-8 Struct

To ensure that the ctypes wrapper and c struct that represents the Chip-8 are always packed the same, we autogenerate both the c struct and ctypes wrapper. The generation is performed by `defineChip8VMStruct.py`. The top portion of this file is where fields of the struct are defined:

```python
STRUCT_DEFINITION = lambda : [
    # Name        Type                 Description
    ('hexes',     array(u8,  '80'),    'Hexsprite pointer'),
    ('VRAM',      array(u8,  '0x100'), 'Video memory'),
    ('stack',     array(u16, '0x10'),  'Address stack'),
    ('V',         array(u8,  '0x10'),  'General purpose registers'),
    ('SP',        u8,                  'Stack pointer'),
    ('PC',        u16,                 'Program counter'),
    ('I',         u16,                 'Address register'),
    ('DT',        u8,                  'Delay timer'),
    ('ST',        u8,                  'Sound timer'),
    ('W',         u8,                  'Wait register'),
    ('K',         u16,                 'Key IO registers'),
    ('seed',      u8,                  'Seed for RNG'),
    ('wait',      u8,                  'Chip-8 in wait mode'),
    ('clock',     u64,                 'Time since simulation began'),
    ('freq',      u16,                 'Frequency as a factor of 60Hz'),
    ('diffX',     u8,                  'VRAM diff X position'),
    ('diffY',     u8,                  'VRAM diff Y position'),
    ('diffSize',  u8,                  'VRAM diff size'),
    ('diffClear', u8,                  'Indicate a CLS instruction'),
    ('diffSkip',  u8,                  'Flag to indicate a skipable DRW instruction'),
    ('quirks',    u8,                  'Flag to indicate quirky instructions for specific ROMs'),
]
```

Fields can be added here. **NOTE:** that adding fields early in the list will change the position of the rest of the elements, this could damage game files as memory queries that refer to registers may no longer be valid.

The current format of the Chip-8 struct includes the fields as a union with RAM, which is encoded as 4096 bytes of memory. If the Super Chip-8 wants to be supported in the future this setup will have to change as there will not be enough room for VRAM.

The fields of the struct CANNOT be pointers as this will prevent the struct from being pickled (needed for a number of tasks in the app, saving state, loading state, parallelization, etc.).

## Updating Version Numbers

The version number is tracked by the file `chipgr8/VERSION`. This is a plaintext file which should contain only the version text (eg. 0.0.3). This file is read by `chipgr8/__init__.py` and `setup.py`. Any other files that need the version should refer to this file as the single source of truth.

## Building Wheels

Prior to building wheels, ensure that the version number is correct. If you are going to be pushing a new build to Pip you will want to increment the version number in some way as older versions CANNOT be overwritten.

### Locally

To build locally run

```
python setup.py sdist bdist_wheel
```

This will produce a package and a set of wheels (based on your machine) in `/dist`. These files will allow for those on the same platform to avoid building the c code of our project from source. In order to support windows however, we need to make 4 additional builds, we can do this using [appveyor](https://www.appveyor.com/).

### Remotely

Login to appveyor and open the Chip-G8 project. In the top right click `NEW BUILD` and then wait for the build to finish. The build performs 4 jobs, one for python36, python 37, python36-x64, and python37-x64. Once these are done save the 4 artifacts produced to your computer. You can find the artifact of a job by clicking on the job and then clicking `Artifacts`.

The 4 wheel files produced by appveyor need to be placed in `/dist` with the files produced from your local build.

## Deploying to Pip

Deploying to pip is as easy as running the following command and logging in

```
twine upload dist/*
```