
---
### `spec.md`
```markdown
# Nova Language Specification (v0.1)

Nova is a **static, procedural programming language** designed for simplicity and cosmic elegance.

---
## 🌌 Keywords
- `create` → define functions
- `star` → declare variables
- `echo` → print output
- `when` / `otherwise` → conditionals
- `cycle` → loops
- `yield` → return values
---

## 📖 Example Program

<!-- create main() -> int {
    star i: int = 1;
    cycle i <= 5 {
        echo i;
        i = i + 1;
    }
    yield 0;
} -->


## Grammar

program        ::= { function_decl }
function_decl  ::= "create" IDENT "(" [ param_list ] ")" [ "->" type ] block
param_list     ::= IDENT ":" type { "," IDENT ":" type }
block          ::= "{" { statement } "}"
statement      ::= var_decl | expr_stmt | yield_stmt | if_stmt | while_stmt
var_decl       ::= "star" IDENT ":" type "=" expression ";"
expr_stmt      ::= expression ";"
yield_stmt     ::= "yield" [ expression ] ";"
if_stmt        ::= "when" expression block { "otherwise" block }
while_stmt     ::= "cycle" expression block

expression     ::= assignment
assignment     ::= IDENT "=" assignment | logical_or
logical_or     ::= logical_and { "||" logical_and }
logical_and    ::= equality { "&&" equality }
equality       ::= comparison { ( "==" | "!=" ) comparison }
comparison     ::= term { ( "<" | ">" | "<=" | ">=" ) term }
term           ::= factor { ( "+" | "-" ) factor }
factor         ::= unary { ( "*" | "/" | "%" ) unary }
unary          ::= ( "!" | "-" ) unary | primary
primary        ::= INT | STRING | "true" | "false" | IDENT | function_call | "(" expression ")"
function_call  ::= IDENT "(" [ arg_list ] ")"
arg_list       ::= expression { "," expression }

type           ::= "int" | "bool" | "string" | "void"

