Roadmap for IKForth

# DONE
* Migrate from OpenWatcom's wasm to flat assembler (fasm) - see [#3](../issues/3).
* Support for Direct Threaded Code (DTC).

# TODO
* Implement [readline](https://cnswww.cns.cwru.edu/php/chet/readline/rltop.html)-like editing capabilities in ACCEPT (WIN-ACCEPT currently)
* Implement native Linux x86 loader with either C (gcc) or assembler (fasm)
    * proper signal handling
* Implement platform-specific Forth words for Linux x86.
* Migrate from OpenWatcom's wmake to GNU's make.
* Implement bare-bones assembler to support meta-compilation.
* Implement bare-bones IKForth kernel using assembler above:
    * use STDIN for input
    * use STDOUT for output
* Implement Forth2012 words, see
    * http://forth-standard.org/
    * http://www.forth200x.org/
