This file will describe the general architecture of the Cyth compiler

Major components:

utilities:  a series of simple utilities, that are not necessarily specific to the cyth language. 
	there is a 1-to-1 correspondence between these utilities and the csu (cyth standard utilities) namespace
	these utilities include:
		gen_exception
		logger
		regex
		UTF8_string
		type_erasure
		lexer
		parser

controller: tracks which modules have been parsed and processed
	
parser: a parser, lexer, and macro processor that takes in text and outputs an abstract syntax tree

AST:  the abstract syntax tree, which records the algorithms in the program
symbol_table:  a nested group of tables, exists in parallel with the AST, that keeps track of all the names available in each scope

AST_processors: a series of visitors that loop up and down the AST applying various processing algorithms.  
				These can be easily extend to include interpreters, compilers, and hopefully even be able to generate new ASTs (for example, to 
				implement a hardware derivative eventually)