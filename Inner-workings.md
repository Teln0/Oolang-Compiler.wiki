Here is what the compiler currently does after being given a string of source code :
- Scanning / Lexing for tokens.
- Parsing into an AST
- Reading type declarations from the AST and turning them into `TyDef`s.
- Iterating through all `ASTPath`s and if possible adding to them a corresponding `TyDef` index (`TyDef`s are stored in an array).
- Register all of the generic bounds, super classes, impls, members, etc...
- Type check all the generic bounds, super classes, impls, members, etc...