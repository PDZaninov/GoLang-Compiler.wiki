# Lexical Elements
* ## Comments  
    C style line comments are supported for both single line and block comments
* ## Keywords
    Support the following keywords:
    (Bolded keywords are not implemented yet)
    > break   func    case    **defer**    **map**  
    > struct    else    package    switch  
    > **const**    if    **range**    type  
    > **continue**    for    import    return    var
* ## Integer Literals 
    >  42 0600 0xBadFace  
    
    Integers in hexadecimal are not supported
* ## Floating-point Literals  
    > 72.40 2.71828 1.e+0

    Decimal numbers are supported but exponent values are not supported
* ## Imaginary Literals
    > 0i 0.i 2.71828i

    Not supported
* ## Rune Literals  
    > 'a' '\t' '\\''

    Not supported
* ## String Literals
    > "Hello, world!\n"  

    Strings can be encoded in UTF-8 format and escaped
# Types
* ## Method Sets
    Interfaces are not supported but method receivers on a struct type will be implemented.
* ## Boolean Types
    True and false identifiers are supported and can be assigned
* ## Numeric Types
    Supported numeric types: int, float32, float64
* ## String Types
    String types are supported, but chars as a basic literal is not implemented
* ## Array Types
* ## Parser Goal
* ## Struct:  
    Empty struct   
    Struct selectors  
    Struct method receivers  

* ## Keywords:
    Defer    
    Labels   
* ## Builtins:  
    Append  
    Assert  
    Panic  
    Make  
    Range  
      ---- for loop with range  
* ## Variables:  
    Type checking  
    Const variables  
    Blank variables  
    Global variables  
    handle bit types  
    char basiclit  
    Assign multiple variables from a multiple return function  
    Variables can be assigned Nil types  
    Arrays:  
        ----Pointer Type  
        ----2D Arrays  
    Maps:  
        ----Map type declaration  
    Slices:  
        ----2D slices  
    Pointers:  
        ----Object/struct pointers  
            ----object pointers retreived from a selector call  
        ----Array of pointers  
* ## Functions:  
    Method receivers - Functions for structs, signature will point to which struct  
    Function Literals/Closure  
    Recursion  
    Returns:  
        ----Blank returns  
        ----Naked returns  
        ----Multiple type returns  
        ----Return pointers leaving them on heap  
    Parameters:    
        ----Primitive and nonPrimitive type parameters  
        ----Variadic Parameters  


