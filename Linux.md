# Flags to enable when playing on Linux

- msxml3 (4&5 won't work)
- protontricks 16810 corefonts


Proposed setup (untested, todo figure out meaning of n,b)
> Properties > General > Launch Options
>
> WINEDLLOVERRIDES="msxml3=n,b;d3dx9_43=n,b" %command%