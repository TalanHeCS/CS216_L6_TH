**NG 8/7/2026**
* **To provide you with thorough feedback, I read your code line by line, sometimes multiple times**. Jumping from file to file is too time-consuming. Unless noted otherwise, place your class definitions above main() and all function definitions below main(), all in one file. While the industry standard involves multi-source file programs, we will use a single file format for these labs unless instructed otherwise. Submit a fully completed lab by the due date using the correct GitHub invite link to get a second chance
* **feedback.md is for instructor use only**: please DO NOT change the feedback.md; make a copy if needed; do not add anything; if you do not understand the feedback, let me know asap (mymail.laccd.edu, grigorn@laccd.edu)
* if you do not understand feedback, let me know asap
* if any, items with (-X) - no deductions this time, serve as a warning; please ensure these errors are corrected, as repeating them in future assignments will result in X points being deducted
* in feedback, #N means line number, e.g., 
```text
* #25  global var(s); only constant may be global -10
meaning: see line #25 ; -10 deduction points for the mistake
```
* **class definition style & standards**:  first, member vars  one per line and do not forget to initialize them to state; although private is a default access specifier, still label private members  clearly for better readability; second- functions: separate group of functions  by a blank line; either matching setter/getter pairs or list all setters back to back and list all getters back to back; start with a default c’tor, followed by  copy c’tor (if any), then other c’tors in the order of increased number of arguments, d’tor- right after c’tor(s), overloaded functions- list them back to back in the order of increased number of arguments;  all accessor/getter functions, except for static function,  should be const; all functions with more than one statement should be normal (defined externally, outside of the class and below main()), no inline functions with more than one statement; initialize all member variables to appropriate default values at the time of definition; all member variables must be private; classes must provide a strong exception guarantee; must have default c’tor; implement Rule of Three when necessary;  to promote strong exception guarantee and to reduce redundancy, all setter functions, including c’tors, must call a setter function that sets all member variables
* **strong exception guarantee**: this guarantee acts as a transaction. If the operation successfully completes, all changes take effect; if it fails mid-execution, all partial changes are completely undone. If incoming values are invalid, do not change member variables; provided all member variables have been initialized to a valid state in the class definition and c’tors, the object will always be valid
* **there is no such thing as a partially valid record or set of related data** (let's say, a Creature record in an input file). If any required field (e.g., health, strength) in a record is invalid, then the entire record must be considered invalid. As a developer, your responsibility is to validate the input, not to "fix" it by replacing invalid values with defaults. Doing so changes the user's data and assumes you know what they intended to enter. In general, you should not guess what the user meant or silently modify invalid input. Instead, detect the invalid record and handle it according to the program's requirements (for example, by rejecting it or reporting an error). 
* **classes must completely manage their own failures**; classes must catch and handle internal errors locally to maintain safe, fully encapsulated invariants. In other words, classes must maintain encapsulation by catching and handling internal exceptions locally. According to the C++ Core Guidelines, an object should achieve the no-fail or strong exception guarantee by rolling back state or swallowing expected failures internally so callers aren't burdened with cleanup.
* in  CS 216, **  if a lab submission does not comply with posted instructions, it will result in a loss of an attempt; further feedback will not be provided, and additional attempts will not be granted 
* multiple return statements in a non-recursive function; may result in unreachable return; use if/else and/or use a variable to store the results and return the variable; e.g. a function to check the length of a string, function to validate account number,  short validations can be done in the return statement; e.g.  return a<MIN_LENGTH;  e.g. return a*6==b*7;  do not use return to  abruptly terminate if or loop ; moving forward, using return in if or loop statempt to alter the naural flow, will result in grade of zero and no additional attempts will be provided  -10
```text
//pseudocode
int foo(){
int result =0
if (cond1)
	result=1
else if (cond2)
	result=2
else
	result =3
return result
}
```
* 79 – should output as a proper fraction -2
* 
* function definition(s) above main() ; all functions definitions must be below main() -10
* #98-106  and like: excessive use of cout/cin/ file stream/and/or endl and/or << >> results in unnecessary computational expense (time and space); applies to all output, not just menu; << and >> are not just symbols, they are  operators with functions “behind” them; calling an object ( cin, cout, infile, etc., is a computation expense  as well, menu options should be on separate lines in the source code and console; same applies when working with files -5
* << not needed between strings
* put ‘\n’ is at the end of the previous line whenever possible
* Should print a couple of blank lines before the menu to separate from the lines of text above it * no need for the “.” at the end of menu options; it is just clutter, but no useful info to a user
*  e.g., input>>name>>id>gpa; 
```text
//e.g.
cout<<fixed<<showpoint<<setprecision(2); //needed once only unless they need to be changed

cout << "\n\nMenu:\n" //note \n\n before Menu – automatically creates separation
        "1. Encrypt\n" //not ‘\n’ at the end of the previous line for better readability
        "2. Decrypt\n"

```
* missing 3 args Fraction c’tor-2
 * missing SetFraction functions  -2
*  #13 : poor Id(s)  and/or inconsistent naming convention; ids should be self-documenting and as short as possible; use verbs for functions and nouns for variables; use camel-casing for variables (errorMessage) enum & const should be in upper case with words separated by “_”, e.g., MAX_TERMS, PRINT_RECORDS; pointer variables should start with p( if single)  or pp( if double pointer); flags isValid ( clearly what true would mean); if copying – e.g rhsQueue or scrQueue ( rhs- right-hand side, src – source); do not use IDs and default values that are same as or very similar to C++  keywords and functions; no need to call an array “array” or “arr”- it is obvious; vars should not be called value;  one char identifiers (e.g. j,k, i) are only suitable for loop counters;  -2
```text
 (int n = 0, int d = 1
```

* 16 and like – cannot do that, violates strong exception guarantee:  this guarantee acts as a transaction. If the operation successfully completes, all changes take effect; if it fails mid-execution, all partial changes are completely undone. If incoming values are invalid, do not change member variables; provided all member variables have been initialized to valid state in the class definition and c’tors, the object will always be valid; there is no such thing as a partially valid record (let's say, a Creature record in an input file). If any required field  ( e.g., health, strength) in a record is invalid, then the entire record must be considered invalid. As a developer, your responsibility is to validate the input, not to "fix" it by replacing invalid values with defaults. Doing so changes the user's data and assumes you know what they intended to enter. In general, you should not guess what the user meant or silently modify invalid input. Instead, detect the invalid record and handle it according to the program's requirements (for example, by rejecting it or reporting an error).  -5
*  test runs not included -10
*  13 and like: inline functions do not adhere to the best practices; an inline function may have only one statement; an inline function tells the compiler it may replace the function call with the function's code at the call site; this can eliminate the overhead of a function call and improve performance for simple operations, however, large inline functions increase code size and can actually reduce performance due to instruction-cache inefficiency; in other words, inlining it duplicates its entire body wherever it is called; in other words, if you call an inline function 5 times, these five calls will be replaced with  5 copies of the code from the inline function=>this drastically increases your binary size and can hurt performance by degrading your CPU's instruction; furthermore, if you split a class into a header (.h) and source (.cpp) file (normal industry practice), an inline function's definition must remain in the header file (.h) so every source file can see it =>this exposes the implementation rather than hiding it in the .cpp file (normally distributed only as compiled object code or libraries- not easily readable by a human), making it easier for anyone modifying the header to change the function's behavior. It also means that changes to the inline function typically require recompiling every source file that includes the header. -10

* readability, comments; do not state the obvious, do not reiterate/duplicate the code,  AI and the textbooks reiterate/duplicate the code because they try to teach something, as a way of explanation; remove outdated code- it is disrespectful to leave outdated/commented out code; comments are supposed to help understand the code and not create unnecessary clutter; comments should be to the right of the statement whenever possible, not above => those who need to read them – will find them and read, those who do not will go to the next line; "Code never lies, comments sometimes do." - Ron Jeffries”; every C++ programmer knows how const, structs, function prototype looks like; what’s is the goal of excessive ____ and ****? what is the purpose of the comments as this(ese) one(s)? -5
```text
 // constructor - default to 0/1 if nothing passed in
    Fraction(int n = 0, int d = 1) 
```
*  9 and like: initialize all member variables at the time of definition to default valid state (makes defaults obvious, reduces code duplication, prevents uninitialized variables) to avoid initialization lists and improve readabilty; members are initialized in the order they are declared in the class, not the order they appear in the initialization list; every time you add a new member that needs initialization, you may need to update in multiple locations;  pre C++11,  members could not be initialized in the class definition so it made sense to use initialization lists; nowadays, use initializations list only when it is absolutely necessary and there is no other way around it  ( const members, references, base classes) -5
* missing FractionException Class -10
* allows negative fractions -5
* 345 a  user should be able to enter whole for the fraction, e.g. 5 6/7 -5
* 
***
