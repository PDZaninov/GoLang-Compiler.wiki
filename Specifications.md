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
#Types
    * ## Method Sets
    Interfaces are not supported but method receivers on a struct type will be implemented.
* ## Boolean Types
    True and false identifiers are supported and can be assigned
* ## Numeric Types
    Supported numeric types: int, float32, float64
* ## String Types
    String types are supported, but chars as a basic literal is not implemented
* ## Array Types
