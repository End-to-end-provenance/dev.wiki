# Papers describing systems and tools similar to RDataTracker

[StarFlow: A Script-Centric Data Analysis Environment](https://dash.harvard.edu/handle/1/4797264)
This paper describes a Python-based system that is quite similar in spirit to RDataTracker. It uses a combination of static and dynamic analysis to track dependencies and do "auto-updating" of results, by determining what has changed that might affect the output.

[IncPy: Automatic memoization for Python - Philip Guo](http://www.pgbovine.net/publications/IncPy-memoization-in-Python-interpreter-preliminary_TaPP-2010.pdf)
This paper describes the incremental Python interpreter that uses a somewhat different approach to save recomputation. There is a later version of the system described in [Using Automatic Persistent Memoization to Facilitate Data Analysis Scripting](Using Automatic Persistent Memoization to Facilitate Data Analysis Scripting) and there is a [web site](http://www.pgbovine.net/incpy.html) that gives a high level overview. Here is the [github repository](https://github.com/pgbovine/IncPy).