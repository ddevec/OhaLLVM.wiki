The SpecSFS repository contains a set of LLVM analysis tools including a context sensitive and context insensitive version of Andersen's Points-to analysis, and a backward static slicer.

The repository can run these analyses in either traditional mode, or including dynamic run-time information to create an optimistic static analysis.

# = Setting up the Repository =

First, download from gitlab:

    git clone git@gitlab.endplay.eecs.umich.edu:ddevec/specsfs.git

Install llvm-3.1

    If this proves a challenge, instructions can be found [[ddevec:notes|here]] (in section installing llvm-3.1)

Install libbdd and gproftools:

    sudo apt-get install -y libbdd-dev libbdd0c2 google-perftools libgoogle-perftools-dev libgoogle-perftools4

Checkout the tools:

    git clone git@gitlab.endplay.eecs.umich.edu:ddevec/sfs_bins.git

(Note: the tools require python and perl, install them if you don't have them)

Add the following to your bashrc:

    export SFS_DIR=<your specsfs build directory ex ~/specsfs/build>
    export LLVM_DIR=<Your llvm prefix directory ex ~/llvm-3.1/prefix>
    export SFS_TOOLS_DIR=<your sfs_bins dir checkout ex ~/sfs_bins>
    export PATH=$PATH:$SFS_TOOLS_DIR:$LLVM_DIR/bin
    export LIBRARY_PATH=$LIBRARY_PATH:/usr/lib/x86_64-linux-gnu:$SFS_TOOLS_DIR:$LLVM_DIR/lib
    export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/x86_64-linux-gnu:$LLVM_DIR/lib

Then source your bashrc:

    source ~/.bashrc

Configure the analysis tools (requires cmake):

    cd specsfs
    mkdir build
    cd build
    cmake ..
    make

Hopefully it built (but probably not).  If it didn't help figure out what was missing and either add steps to the wiki, or fix the broken source.

= Running Analyses =

This section outlines how to run the analysis tools on your code...

== Compiling Code Bases ==

To run analyses tools on codebases the codebases must first be compiled into a monolithic llvm binary.  The sfs_bins repo has tools to do this.

Generally the approach is to convince your compilation suite to compile with my-llvm-clang, link with my-llvm-clang, and archive with my-llvm-ar.

For autotools and automake projects, the standard way to do this is:

    CC=my-llvm-clang LD=my-llvm-clang AR=my-llvm-ar ./configure
    make

This should create in the binary directory a binary (like normal), and unoptimized .bc (llvm bitcode) file, and an optimized .preopt.bc file.  Your analysis should run on the .preopt.bc file

== Using the analyses ==

=== Running pure static analysis ===

To run the pure static slicing analyses:

    opt [binname.preopt.bc] [Options] [PtsAnalysisFlag] -static-slice -disable-output 2> [your analysis debug output here]

Where PtsAnalysisFlag is:

    -SpecAnders - Andersen's Points-to analysis
    -SpecAndersCS - Context-sensitive Andersen's Points-to Analysis

Options include:

    Slicing:
        -slice-no-control-flow - Does data-flow slice (instead of control flow)
        -slice-do-random - Slices random instructions
        -slice-random-seed=X - sets random seed to X
        -slice-save-file=OUTFILE - Saves the sliced sinks to a file
        -slice-load-file=INFILE - slices the sinks saved in infile
        -slice-outfile=OUTFILE - Saves the output of the slice (for use by other tools) to a file
        -slice-reconstruct-outfile=X - Creates a reconstruction of the program from the slice

    Points-to:
        -anders-no-spec - Disables optimistic analysis
        -alias-test - Gathers statistics on alias information
        -dyn-alias-tester - Tests alias sets against dynamic profiled data (if available)

        -specsfs-do-inst - Instruments binary to check for invariant violations

=== Running Optimistic Static Analysis ===

To run optimistic static analysis you must first gather dynamic invariants

    # No .bc in first arg
    #    Second arg (and beyond) are libraries that the program needs to be compiled with, like -pthreads or -lgtk
    create-inst [binname.preopt] [library flags]

This will create 4 instrumented binaries:

    binname.preopt.edge   - Measures basic block use counts (for dead code elimination)
    binname.preoopt.indir  - Tracks indirect function calls (for indirect function call targets)
    binname.preopt.callstack - Gathers callstack checks     (for dead callstack elimination)
    binname.preopt.alias    - Gathers alias information for the dyn alias checker (not needed for optimistic analysis)

Run these analyses to gather likely invariants over your tests.  When run these analyses will gather likely invariants and save them into a likely invariant file.  This file can be specified through the environment variable SFS_LOGFILE at runtime:

    SFS_LOGFILE=prof.edge ./binname.preopt.edge <args>

Multiple profile files can be merged together:

    # For indir callstack and alias files:
    $SFS_DIR/merge_logfiles [infiles] > outfile
    # for edge info:
    cat [infiles] > outfile

Then, run the speculative optimistic hybrid analysis:

    opt [binname.preopt.bc] [Options] [InvFlags] [PtsAnalysisFlag] -static-slice -disable-output 2> [your analysis debug output here]

Where InvFlags are:

    -dyn-alias-file=X - load dynamic alias invariants
    -dyn-edge-file=X - load dynamic edge count invariants
    -indir-info-file=X - load indirect function call invaraints
    -dyn-calls-file=X - load callstack invaraint file

This should cause your analyses to run speculatively, with the added invariants (unless the -anders-no-spec flag is passed).
