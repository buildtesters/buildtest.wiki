# Categorize by Application

Sorting test alphabetically by application works best if your test are written to 
test a particular software package. This technique makes it easy for end user to 
find software test by application fairly quick.



```
(siddis14-TgVBs13r) buildtest[master ?+] $ tree apps
apps
├── a
├── b
├── c
├── d
├── e
├── f
├── g
├── h
├── i
├── j
├── k
├── l
├── m
├── n
├── o
├── p
├── q
├── r
├── s
├── t
├── u
├── v
├── w
├── x
├── y
└── z
```

The sub directory for each application can look as follows

```
(siddis14-TgVBs13r) apps[master ?+] $ tree a
a
├── amber
│   ├── include
│   │   └── header.h
│   └── src
│       ├── file1.c
│       └── file2.c
└── ansys
```

The source code is placed in ``src`` and header files stored in ``include``

Pros:

* Simple and intuitive way for finding test 

Cons:

* Does not work for application test that use multiple modules
* Can lead to duplicate tests where some tests can be compiled with different compilers + mpi

# Categorize Test by Components

In this method we will categorize test into different components based on the test use case. As a general rule we will
start off by covering compilers, openmp, mpi and gpu.

The directory format can look as follows

The root of ``component`` tree would look like this 

```
(siddis14-TgVBs13r) buildtest[master ?+] $ tree -L 1 components/
components/
├── compilers
├── gpu
└── mpi
```

Any serial test using compilers such as ``gnu``, ``intel``, ``pgi``, ``clang``, etc... can go under ``compilers/apps`` directory

```
(siddis14-TgVBs13r) components[master ?+] $ tree compilers/
compilers/
├── apps
│   ├── clang
│   ├── gnu
│   ├── intel
│   └── pgi
└── commons
    ├── dotprod
    ├── helloworld
    └── jacobi

```

Test that can be cross compiled between compilers such as ``hello world`` program can reside under ``compilers/commons``. In ``commons`` directory, the test should be organized into sub-directory that highlight the name or functionality of the test.

The inner directory structure will be same as outlined above.

### GPU
Similarly gpu application can be written in ``cuda``, ``opencl``, ``openacc``, ``stl``, etc... All of these language 
programming language can be categorized in ``gpu/apps`` and the common gpu apps can be stored in ``gpu/commons``

```
(siddis14-TgVBs13r) components[master ?+] $ tree gpu
gpu
├── apps
│   ├── cuda
│   ├── openacc
│   ├── opencl
│   └── stl
└── commons
    ├── helloworld
    └── matrixmultiplication

```

### MPI

Similarly mpi test specific to an mpi wrapper will go under ``mpi/apps`` with the name of the compiler and test that
are common between mpi can be stored in ``mpi/commons``. At the moment we have not classified test that could be supported with MPI-1, MPI-2, MPI-3. 

```
(siddis14-TgVBs13r) components[master ?+] $ tree mpi
mpi
├── apps
│   ├── intelmpi
│   ├── mpich
│   ├── mvapich2
│   └── openmpi
└── commons
    ├── latency
    ├── p2p_bandwidth
    ├── ping-pong
    └── ring-test
```


We can extend this concept similar to how OpenHPC manages its components see https://github.com/openhpc/ohpc/tree/obs/OpenHPC_1.3.6_Factory/components


## Managing a large collection of Tests

There are some questions we need to think about apart from categorizing test

- How many total test do we support? 
- Should we leverage test from other vendors, hpc sites. What about incorporating test with existing license
- Should we accept a test for an unpopular software that is not be a popular. 
- Define a policy to archive test 
- Have a mechanism to allow community voting on test or some metric to determine which sites have run the particular test.
- Define a list of maintainers per test

Q1: How many total test do we support?

A1: This could be a threshold defined in the framework ``BUILDTEST_TEST_LIMIT=1000`` let's say and total test library must be within this limit. We want a sustainable set of test that are useful.

Q2: Should we leverage test from other vendors, third party, hpc sites. What about incorporating test with existing license

A2: To be on safe side we should try to develop our own test and not rely on other maintainers unless we know what the test is doing

Q3: Should we accept a test for an unpopular software that is not be a popular. 

A3: This needs to be determined by project maintainers




