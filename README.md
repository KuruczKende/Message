class Process {
    contains Worker[] workers
}

abstract class Worker.

class Tokenizer extends Worker{
    Shingler[1] shingler
}

class Shingler extends Worker{
    ScalarProductInput[1..*] scalarProduct
}

class ScalarProduct extends Worker{
    contains ScalarProductInput[2] inputs
}

class ScalarProductInput.

//Scope
scope node = 100, Process = 1.

//Instance
Process(cosineSimilarity).
Tokenizer(t1).
workers(cosineSimilarity,t1).
workers(cosineSimilarity,s1).
shingler(t1,s1).
//!shingler(t1,s1).
default !shingler(t1,*).
workers(cosineSimilarity,sp1).
inputs(sp1,i1).
inputs(sp1,i2).
scalarProduct(s1,i1).
scalarProduct(s1,i2).
!exists(ScalarProduct::new).

//Predicates
//útmutató

pred important(x) <-> 
    Shingler(x),
    shingler(y1,x),
    shingler(y2,x),
    y1!=y2.

error pred notImportant(x) <-> 
    Shingler(x),
    !important(x).

default !scalarProduct(*,i2).
error pred 'i sad'(x) <-> 
    ScalarProductInput(x),
    scalarProduct(y1,x),
    Shingler(y1).
