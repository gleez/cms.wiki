Here are collected some guidelines and parting words for developers

## Semantic Actions

When creating a GUI please follow these simple rules:

### Unified class names for buttons

+ All buttons must have `btn` class
+ All buttons leads to the destruction of the data must have `btn-danger` class
+ All buttons leads to the creation of the data must have `btn-success` class
+ All buttons confirming some state (eg, _OK_ ) __don't__ have `btn-primary` class, only `btn` class
+ All buttons leads to a change of the data (such as editing) __don't__ have `btn-primary` class, only `btn` class
+ All buttons __don't__ have `btn-large`, `btn-small`, or `btn-mini` classes, except in exceptional situations

In each theme style of the buttons can be designed individually.