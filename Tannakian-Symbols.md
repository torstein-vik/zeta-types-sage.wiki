This page will be used for planning the code for Tannakian symbols.




The tannakian symbols module should feature one main class; TannakianSymbols. This might extend CombinatorialFreeModule, but in that case we have to take care and make sure we override everything we need to. The class itself should have a constructor taking a monoid as an input, and an optional argument 'multiplicative' signifying which of Monoids().Commutative() and AdditiveMonoids().AdditiveCommutative() the monoid should be 'embedded' into. We will also need a function to create elements from element-multiplicity-tuple-arrays, and a parser. The parser should be able accept a wide variety of constructions, although this will be more thoroughly planned out later. Importantly, TannakianSymbols should have an Element-subclass, which contains all of our computational functions, along with some monadic and traversal-like functions, and representation functions.