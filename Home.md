# librsync reimplementation in Rust

## Observations

* The [librsync](https://github.com/librsync/librsync) code is not bad, but has some performance problems and may have safety problems.
* I wouldn't choose to write code that handles untrusted input in C, in 2016.
* I would write a lot more tests.
* I like Rust.
* It's probably possible to support the existing librsync C API on top of a Rust implementation.
* There is already a Rust binding to the C API, https://github.com/mbrt/librsync-rs
* Advantages of Rust?
  * Rust safety guarantees seem like a good fit for the buffer management librsync needs to do
  * Potentially can run multiple threads for IO and hashing 
  * Built-in dictionary/tree structures might perform better than the fairly naive ones in librsync

## A plan

* Make a new implementation in pure Rust that supports the same formats.
* Three layers:
  * `librsync-impl-rs`: pure Rust, non-blocking state machine, on buffers provided by caller
  * `librsync-capi-rs`: support the same librsync C API on top
  * `librsync-crosstest`: check interoperability
    * They produce the exact same output (however, deltas could be better.)
    * Can consume each other's output 
* Implement the core librsync 

Things to improve:
* be clearer about the push vs pull APIs?