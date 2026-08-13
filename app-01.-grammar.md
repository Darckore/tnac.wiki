# tnac grammar

```
program:
  import-seq module-def
  module-def

import-seq:
  import-directive
  import-seq import-directive

import-directive:
  _import compound-name [alias-decl]

alias-decl:
  _as undeclared-identifier

module-def:
  entry-def scope
  scope

entry-def:
  _entry func-params

scope:
  expr-list

expr-list:
  ret-expr
  expr-list : ret-expr

ret-expr:
  expr
  _ret expr

expr:
  decl-expr

decl-expr:
  assign-expr
  var-decl
  func-decl

assign-expr:
  logical-or-expr
  id-expr assign-operator assign-expr

logical-or-expr:
  logical-and-expr
  logical-or-expr '||' logical-and-expr

logical-and-expr:
  equality-expr
  logical-and-expr '&&' equality-expr

equality-expr:
  relational-expr
  equality-expr equality-operator relational-expr

relational-expr:
  bit-or-expr
  relational-expr relational-operator bit-or-expr

bit-or-expr:
  bit-xor-expr
  bit-or-expr '|' bit-xor-expr

bit-xor-expr:
  bit-and-expr
  bit-xor-expr '^' bit-and-expr

bit-and-expr:
  additive-expr
  bit-and-expr '&' additive-expr

additive-expr:
  multiplicative-expr
  additive-expr additive-operator multiplicative-expr

multiplicative-expr:
  pow-expr
  multiplicative-expr multiplicative-operator pow-expr

pow-expr:
  unary-expr
  pow-expr pow-operator unary-expr

unary-expr:
  postfix-expr
  unary-operator unary-expr

postfix-expr:
  primary-expr
  call-expr
  dot-expr
  tail-expr
  bind-expr

call-expr:
  postfix-expr args

dot-expr:
  postfix-expr '.' id-expr

tail-expr:
  postfix-expr '@'

bind-expr:
  postfix-expr bind-args

primary-expr:
  result-expr
  literal-expr
  id-expr
  typed-expr
  anonymous-function
  conditional-expr
  '(' expr ')'
  abs-expr
  array-expr
  type-check-expr
  io-expr

io-expr:
  _io io-sequence

io-sequence:
  ''
  io-sequence io-clause

io-clause:
  '<-' unary-expr
  '->' id-expr

type-check-expr:
  type-id '?' unary-expr type-resolver

type-resolver:
  ''
  '->' unary-expr

type-id: one of
  _int _flt _bool _array _cplx _frac _fn _undef

array-expr:
  '[' arg-list ']'

abs-expr:
  '|' expr '|'

conditional-expr:
  condition cond-body ';'
  condition '->' cond-short

condition:
  '{' expr '}'

cond-short:
  '{' cond-resolution '}'
  '{' cond-resolution ',' cond-resolution '}'

cond-resolution:
  ''
  expr

cond-body:
  pattern-matcher
  cond-body pattern-matcher

pattern-matcher:
  pattern '->' pattern-body

pattern-body:
  ';'
  expr-list ';'

pattern:
  '{' '}'
  '{' pattern-operator expr '}'
  '{' '!' '}'
  '{' '?' '}'

var-decl:
  undeclared-identifier '=' expr

func-decl:
  _fn identifier func-params closure-capture func-body

func-body:
  ';'
  expr-list ';'

func-params:
  '(' func-param-list ')'

func-param-list:
  ''
  param-decl
  func-param-list ',' param-decl

param-decl:
  undeclared-identifier

undeclared-identifier:
  identifier (not previously declared)

result-expr:
  _result

id-expr:
  identifier (previously declared)
  _this

literal-expr:
  number
  _true
  _false
  _i
  _pi
  _e
  _undef

anonymous-function:
  _fn func-params closure-capture func-body

closure-capture:
  ''
  '<-' capture-clause

capture-clause:
  '[' capture-list ']'

capture-list:
  capture
  capture-list capture

capture:
  id-expr capture-init

capture-init:
  ''
  '=' logical-or-expr

typed-expr:
  type-name args

type-name:
  type-keyword

type-keyword: one of
  _cplx _frac _int _flt _bool _array

args:
  '(' arg-list ')'

bind-args:
  '[' arg-list ']'

arg-list:
  ''
  expr
  arg-list ',' expr

command:
  # id-sequence

keyword:
  '_' id-sequence

compound-name:
  undeclared-identifier
  compound-name '.' undeclared-identifier

identifier:
  identifier-start id-sequence

number:
  int-num
  float-num

float-num:
  digit-sequence '.' digit-sequence

int-num:
  binary-int-num
  octal-int-num
  decimal-int-num
  hex-int-num

binary-int-num:
  '0b' binary-digit-sequence

oct-int-num:
  '0' oct-digit-sequence

decimal-int-num:
  non-zero-digit digit-sequence

hex-int-num:
  '0x' hex-digit-sequence

binary-digit-sequence:
  binary-digit
  binary-digit-sequence binary-digit

oct-digit-sequence:
  oct-digit
  oct-digit-sequence oct-digit

digit-sequence:
  digit
  digit-sequence digit

hex-digit-sequence:
  hex-digit
  hex-digit-sequence hex-digit

pattern-operator: one of (== is optional)
  < <= > >= != [==]

assign-operator: one of
  =

logical-operator: one of
  && ||

equality-operator: one of
  == !=

relational-operator: one of
  < <= > >=

pow-operator: one of
  ** //

multiplicative-operator: one of
  * / %

additive-operator: one of
  + -

unary-operator: one of
  + - ~ ! ? @

operator: one of
  . + - ~ * / % | ^ & ! ? = ** // < > <= >= == != && || -> @

string-literal:
  ' anything '

id-sequence:
  identifier-char
  id-sequence identifier-char

identifier-start: one of
  a b c d e f g h i j k l m n o p q r s t u v w x y z
  A B C D E F G H I J K L M N O P Q R S T U V W X Y Z

identifier-char: one of
  a b c d e f g h i j k l m n o p q r s t u v w x y z
  A B C D E F G H I J K L M N O P Q R S T U V W X Y Z
  _ 1 2 3 4 5 6 7 8 9 0

binary-digit: one of
  0 1

oct-digit: one of
  0 1 2 3 4 5 6 7

non-zero-digit: one of
  1 2 3 4 5 6 7 8 9

digit: one of
  0 1 2 3 4 5 6 7 8 9

hex-digit: one of
  0 1 2 3 4 5 6 7 8 9 a b c d e f A B C D E F

comment:
  ` anything `
  \ anything '\n'

```