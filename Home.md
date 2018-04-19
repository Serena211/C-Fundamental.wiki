Welcome to the C-Fundamental wiki!
c++
Data:
sizeof(int) ->32/16
never mix signed with unsigned
never define a variable without providing an meaningful initial value. X int a;
no nested function 
Scope: each {}  => namespace
reference must be defined by providing a valid initializer => int i = 10; int& ref = i;
pointer: hold a memory address => int i = 10; int* p = &i; //take the address of var i =>int* p = nullptr //invalid address
array: stack, need to know init size
vector: acceptable overhead compare to array. worth it
struct vs class:
  struct is an aggregation of a bunch of arbitrary types =>just bundled data, no complicated logic at all
enumeration: enum class Test {};
Const qualifier: always use "constexpr" to explicitly indicate a compile-time constant
Logic:

