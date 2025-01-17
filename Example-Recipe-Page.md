# Example Recipe Definitions

```
T::LineBlock
  All(Token => Token.Type == T::Whitespace || T::Literal) 
    && All(Token).Count > 0
  T::EndOfLine

T::Whitespace
  All(Token => T::SpaceSymbol || T::TabSymbol)
    && All(Token).Count > 1

T::Literal
  T::BoolLiteral
    || T::StringLiteral 
    || T::NumberLiteral

T::StringLiteral
  T::StartQuoteSymbol
  All(Symbol) 
    && All(Symbol).Count > 0
  T::EndQuoteSymbol

T::NumberLiteral


T::BodyBlock
  T::StartOfBodyBlock
  All(Token => Token.Type == T::LineBlock)
    && All(Token).Count >= 0
  T::EndofBodyBlock

T::ReturningBodyBlock
  T::StartOfBodyBlock
  All(Token => Token.Type == T::LineBlock)
    && All(Token).Count >= 0
  T::ReturnLineBlock
  T::EndofBodyBlock

T::ReturnLineBlock
  All(Token => Token.Type == T::Whitespace || T::Literal)
    && All(Token).Count > 0
  T::ReturnStatement
  T::EndOfLine

T::ReturnStatement
  T::ReturnKeyword
  T::Whitespace
  T::Literal

```
