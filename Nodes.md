[Home](https://github.com/skapral/simple-graph/wiki)

[Node](https://github.com/skapral/simple-graph/blob/master/src/main/java/oo/simplegraph/node/Node.java) is simple-graph abstract, representing some graph vertex with user-defined data. Simple-graph never makes assumptions about the data nature, held by node - it can be mutable or immutable, simple or complex objects or even lambdas.

Main Node responsibility is - to define semantics of identity for graph vertexes. If node A equals to node B (Objects::equals), simple-graph treats them as the same node.

Following standard node implementations are provided out-of-box:

* [NValue](https://github.com/skapral/simple-graph/blob/master/src/main/java/oo/simplegraph/node/NValue.java) - defines vertex identity by actual equality (Objects::equals) of data.
* [NReference](https://github.com/skapral/simple-graph/blob/master/src/main/java/oo/simplegraph/node/NReference.java) - vertex identity is determined by referential equality of data.
* [NUnique](https://github.com/skapral/simple-graph/blob/master/src/main/java/oo/simplegraph/node/NUnique.java) - each new instance of this node is treated as unique vertex. Holds no data. Usually used for testing.

