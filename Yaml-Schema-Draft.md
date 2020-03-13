YAML Examples 


 
```
# module load example with one version
hello_ex1:
  type: singlesource
  description: "C hello world example1"
  compiler: gnu
  source: hello.c
  scheduler: local
  moduleload:
    key:
      name: GCC
      version: ["6.4.0"]
  cflags:
    - "-O1"

# single test with all version
hello_ex2:
  type: singlesource
  description: "C hello world example2"
  compiler: gnu
  source: hello.c
  scheduler: local
  moduleload:
    key:
      name: GCC
      version: ["*"]
  cflags:
    - "-O1"
```

Example2.py 

```
# module restore example for C
hello_ex1:
  type: singlesource
  description: "C++ hello world example"
  compiler: gnu
  source: hello.cpp
  scheduler: local
  # module collection to restore
  moduleload:
    collection:
      name:
       - GCC
  cxxflags:
    - "-O2"
```

OpenMP example using gnu and intel
-----------------------------------

```
source: hello.c
scheduler: local
compile: yes
matrix: 
  env:
    - OMP_NUM_THREADS=2
  compilers:
   - gnu
   - intel
  cflags:
    gnu:
      - "-O2 -fopenmp"
    intel:
      - "-O2 -fopenmp"

pre_build:
  - echo "pre build commands"
  - time

post_build:
  - echo "post build command"
  - time  
```

Multiple Compilation Flags with gnu and intel compiler
--------------------------------------------------------

Description: hello.c will be compiled with gnu and intel compiler with two combination for cflags for gnu and intel totaling 4 compilations

```
source: hello.c
compile: yes
matrix:
  compiler:
    - gnu
    - intel
  cflags:
    gnu:
      - "-O2 --fast"
      - "-O3"
   intel:
     - "-O2 --fma"
     - "-O1 -g"
```