## VariableNameConventionRule
### severity
Determines reporting severity
1. ERROR
2. WARNING (Default)
3. INFO
4. SUPPRESS

### variable
Determines case convention for non-static variables, fields, and parameters
1. PASCAL
2. CAMEL
3. SNAKE (Default)
4. SCREAMING_SNAKE

### static
Determines case convention for static fields
1. PASCAL
2. CAMEL
3. SNAKE
4. SCREAMING_SNAKE (Default)

## HollywoodPrincipleRule
### severity
Determines reporting severity
1. ERROR
2. WARNING (Default)
3. INFO
4. SUPPRESS

### Ignore
List of classes that should be ignored during the rule scan, separate each class with a `,`. By default, no classes are ignored. 

## DecoratorPatternRule
### severity
Determines reporting severity of class predictions
1. ERROR
2. WARNING 
3. INFO (Default)
4. SUPPRESS

### missingMethodSeverity
Determines reporting severity of missing methods from implementation in the abstract decorator class
1. ERROR
2. WARNING (Default)
3. INFO
4. SUPPRESS

### missingSuperCallSeverity
Determines reporting severity of missing calls to super or the decorator component from a decorator method
1. ERROR
2. WARNING (Default)
3. INFO
4. SUPPRESS

## ClassNameRule
### severity
Determines reporting severity
1. ERROR
2. WARNING (Default)
3. INFO
4. SUPPRESS
### allowCompoundName
Determines if class names are allowed to include compound words separated by camel case
1. True (Default)
2. False
### allowNoun
Determines if class names are allowed to include nouns
1. True (Default)
2. False
### allowVerb
Determines if class names are allowed to include verbs
1. True (Default)
2. False
### allowAnyWord
Determines if class names are allowed to include any words
1. True (Default)
2. False
### allowAnything
Determines if class names are allowed to be anything (still requires valid characters and starting capital)
1. True
2. False (Default)

## PrincipleLeastKnowledgRule
### severity
Determines reporting severity
1. ERROR
2. WARNING 
3. INFO (Default)
4. SUPPRESS

### whitelistedpackage{n}
Any complete packages that you want to whitelist - create one field for each

ex: 
> whitelistedPackage1: java.util

> whitelistedPackage2: java.lang

### whitelistedClass{n}
Any classes that you want to whitelist - create one field for each

ex: 
> whitelistedClass1: java.util.HashMap

> whitelistedClass2: Data.JavaByteCodeAdapter.ClassNode

## SingletonRule
### severity
Determines reporting severity
1. ERROR
2. WARNING (Default)
3. INFO
4. SUPPRESS


## NoMisleadingCharacterClassRule
### 1 class
Pulled for when the number 1 is found in a class. 
1. ERROR
2. WARNING (Default)
3. INFO 
4. SUPPRESS

### 1 method
Pulled for when the number 1 is found in a method. 
1. ERROR
2. WARNING (Default)
3. INFO 
4. SUPPRESS

### 1 field
Pulled for when the number 1 is found in a field. 
1. ERROR
2. WARNING (Default)
3. INFO 
4. SUPPRESS

### 0 class
Pulled for when the number 0 is found in a class. 
1. ERROR
2. WARNING (Default)
3. INFO 
4. SUPPRESS

### 0 method
Pulled for when the number 0 is found in a method. 
1. ERROR
2. WARNING (Default)
3. INFO 
4. SUPPRESS

### 0 field
Pulled for when the number 0 is found in a field. 
1. ERROR
2. WARNING (Default)
3. INFO 
4. SUPPRESS

### 0 class
Pulled for when uppercase I is found in a class.
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 method
Pulled for when uppercase I is found in a method. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 field
Pulled for when uppercase I is found in a field. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 class
Pulled for when lowercase l is found in a class. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 method
Pulled for when lowercase l is found in a method. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 field
Pulled for when lowercase l is found in a field. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 class
Pulled for when uppercase O is found in a class. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 method
Pulled for when uppercase O is found in a method. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS

### 0 field
Pulled for when uppercase O is found in a field. 
1. ERROR
2. WARNING
3. INFO (Default)
4. SUPPRESS


## DependencyInversionPrincipleRule
### ObserverIdentified
Pulled for when similar classes are found. Default is of WARNING severity. 
1. ERROR
2. WARNING (Default)
3. INFO 
4. SUPPRESS

### DepInvPrincipleInfo
Pulled for when the dependency inversion principle is found. 
1. ERROR
2. WARNING 
3. INFO (Default)
4. SUPPRESS


## ObserverPatternRule
### SimilarClassWarning
Pulled for when an observer pattern is found. 
1. ERROR
2. WARNING 
3. INFO (Default)
4. SUPPRESS