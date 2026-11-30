# sysfetch

Prints a one-line system summary (kernel, architecture, timestamp) and
caches the last result to a stamp file so repeated calls are cheap.

No dependencies beyond POSIX `sh`; works in Alpine/busybox containers.

## Usage

    ./sysfetch            # print summary
    SYSFETCH_CACHE=/tmp/mystamp ./sysfetch

Swallows piped stdin, so it is safe to use at the end of a pipeline.
