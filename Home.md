Welcome to the CmpFunc wiki!
This project is created to compare processing time of operations and log() functions for QMIsort project.
The result is below.
The 3rd field is the processing time in microseconds except overhead of function call.
The 5th field is the measured processing time of repeated function call.
The last field is a ratio to rand() function.

    Test : 1000000 times  n = 1024 overhead = 2.2 base(random) = 9.6 (= 11.9 - O.H.)
           3+n : 0.4 ( 2.6 )	rate = 0.04
           3*n : 0.5 ( 2.8 )	rate = 0.06
           n/3 : 0.8 ( 3.0 )	rate = 0.08
           3/n : 1.1 ( 3.3 )	rate = 0.11
         3.0+n : 2.6 ( 4.9 )	rate = 0.27
         3.0*n : 2.5 ( 4.7 )	rate = 0.26
         n/3.0 : 5.5 ( 7.7 )	rate = 0.57
         3.0/n : 2.6 ( 4.9 )	rate = 0.27
        log(n) : 31.9 ( 34.1 )	rate = 3.30
       log2(n) : 10.8 ( 13.0 )	rate = 1.12
      log2N(n) : 14.1 ( 16.4 )	rate = 1.47
      log2c(n) : 17.3 ( 19.5 )	rate = 1.79
log2N() and log2c() returns the most significant "1" bit as log2-oid;
log2N(n) uses binary search,
log2c(n) uses linear search.  
They are faster than `log(n)/log(2)`.
However, log2(n) is the fastest.
log(n) and log2(n) convert data type twice for QMIsort as below.  

    return  (int)log2((double)n);
