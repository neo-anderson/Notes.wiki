Checking if a string is numeric or not  
http://stackoverflow.com/questions/11588571/ios-how-do-i-check-if-a-string-is-numeric-or-not  
http://stackoverflow.com/questions/1320295/check-that-a-input-to-uitextfield-is-numeric-only  
http://stackoverflow.com/questions/6091414/finding-out-whether-a-string-is-numeric-or-not  
```Objective-c
NSScanner *scanner = [NSScanner scannerWithString:testString];
BOOL isNumeric = [scanner scanInteger:NULL] && [scanner isAtEnd];
```
```Objective-c
NSCharacterSet* notDigits = [[NSCharacterSet decimalDigitCharacterSet] invertedSet];
if ([newString rangeOfCharacterFromSet:notDigits].location == NSNotFound)
{
    // newString consists only of the digits 0 through 9
}
```
```Objective-c
BOOL valid;
NSCharacterSet *alphaNums = [NSCharacterSet decimalDigitCharacterSet];
NSCharacterSet *inStringSet = [NSCharacterSet characterSetWithCharactersInString:myInputField.text];
valid = [alphaNums isSupersetOfSet:inStringSet];    
if (!valid) // Not numeric
```