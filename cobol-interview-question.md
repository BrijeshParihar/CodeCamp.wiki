# 	Index and subscript difference(follow up question 1) where we define subscript and what is picture clause for it)
Answer- > Index is displacement or address from the starting position while subscript is occurrence of any array.
Subscript need separate declaration in working storage section as pic 9(04) comp. there is no need separate declaration for index              
We can define index by indexed by keyword in occur clause.

#	Search and search all difference (when will you use search and search all)
Answer- > search is sequential search and search all is binary search 
When table has less record when we can go with search else search all. 
In search we have to initialize index but in search all there no need to initialize index explicitly.

# 	Static call and dynamic call (when will you use static call and when will you use dynamic call.)
In Static call : Object module of main program and subprogram are link-edit within a single link card and create single load module. 
In dynamic call: Object module of main program and subprogram are link-edit separately and create separate load module.
If subprogram frequently changed or called by many programs then we will use dynamic call else static call.(Performance wise static call is best) 

# if A calls B as static and there is some changes in B then what things need to be taken care
Answer- > in this case we have to compile both program 

#	CALL BY REFERENCE, CALL BY CONTENT. 
In CALL BY REFERENCE:  the calling program passes only address of data to the subprogram. If subprogram update any value then it will be reflected in the main program as well . ( CALL BY REFERENCE is default).
In CALL BY CONTENT: the calling program passes only the copy of content to the subprogram. If the subprogram updates any literal value then it will not be reflected in the main program.

#	Difference between INCLUDE and COPY. 
INCLUDE statement is used to include DCLGEN and it expands in code at precompile time and COPY statement is used add copybook and its expands code at compile time.


#	Difference between STOP RUN, GOBACK and EXIT.

STOP RUN : when we use Stop run then its transfer control to Operating system and always recommended in main program 
GOBACK: When we use GOBACK in main program then its transfer control to the OS and when we use GOBACK in subprogram then its transfer control to the main program.
EXIT. Its always transfer control to the calling program so it should we use in subprogram.

#	Difference between Renames and Redefines.
RENAMES clause is used for regrouping elementary data items and gives one name to it and renames should be define at 66 level.
REDEFINES clause is used to use same memory for different data items.

REDEFINES Example: let suppose we need three different layout of one file where we have header, detail and trailer record. So either we can create three different copybook or three different layout define in working storage section 
Or the best way is we can one layout and redefine the same three time as per need.
01 rec pic x(80).
01 Header REDEFINES rec
                05 date                 pic x(8)
                05 filename        pic x(20).
01 Detail REDEFINES rec
05 name               pic x(20)
05 age                   pic 9(2).
05 adr                   pic x(40)
01 Trailer REDEFINES rec
              05 count              pic x(8)

RENAMES Example
01 WS-OLD.
   10 WS-A PIC 9(12).
   10 WS-B PIC X(20).
   10 WS-C PIC A(25).
   10 WS-D PIC X(12).
   66 WS-NEW RENAMES WS-A THRU WS-C.
    
#	When we use cursor or what is cursor. How to handle sqlcode -811.
Answer- >  Cursor is used for fetch multiple rows in embedded sql in cobol.
Life Cycle of cursor : Declare , open , fetch and close

Declare: we can declare cursor in both data division and procedure division. Cursor declaration is not executable part. 
Open : When we open cursor then cursor will execute and put data into a result-set  and put cursor on first row. 
Fetch : Fetch record one by one in loop until we get sqlcode 100.
Close: Close the cursor

#	What happens if code found commit or rollback during fetch record using cursor and How to handle it.
Answer- >  Cursor will closed when it encounter commit or rollback. If we want to prevent to close cursor then we have to declare cursor  “WITH HOLD” option. Default is without hold. 

#	Can we fetch multiples rows from result set at time
Answer- >  Yes we can, with help of “ROWSET POSITIONING” option. 

#	What is “REPLACING” keyword in cobol . 
Answer- >  Use one copybook for different-2 purpose.

Example:  Copybook name  MYCOPY
01 :TAG:-REC.
               05 :TAG:-NAME
05 :TAG:-AGE
05 :TAG:-ADDRESS

COPY MYCOPY REPLACING ==:TAG:==BY==INPUT==.
COPY MYCOPY REPLACING ==:TAG:==BY==OUTPUT==.

#	Can we define occur clause at 01 level. If not then why
No, we can not define occur clause at 01 level. We use occur clause for fields of table not for table so if we use occur clause at 01 .


Answer- >  Use one copybook for different-2 purpose.

13)	COMP, COMP1, COMP2, COMP3. 
Answer- >  COMP is binary usage and data store in binary format.
                                  Size:
01-04  2 Bytes
05-09  4 Bytes
10-18  8 Bytes

COMP3 is packed decimal format. It is used for high storage efficiency. Sign store in last nibble(4 bit)
                                                C for positive number 
                                            D for Negative number

#	What is linkage section 
Answer- >  linkage section is used for pass data from one program to another program.


#	If we pass data from PARM parameter to Cobol program then what should be declaration in linkage section. 
Answer-> we have to define two variable one for to storge length of the data as s9(4) comp and second for variable for data.
Example:
LINKAGE SECTION.
01 data.
  05 ws-len pic s9(04) comp.
  05 ws-data pic x(80).


#	How compare two file and put common record in output file.
First we will sort both input files in ASCENDING ORDER either using sort JCL and internal sort 
Read file1 , file2

Perform PARA-1 UNTIL (FILEI1 = EOF) OR (FILE2= EOF)

PARA-1.

IF FILE1 == FILE2

   WRITE FILE1 to OUTPUT-FILE

   READ FILE1,FILE2

END-IF

IF FILE1 < FILE2

   READ FILE1

END-IF

IF FILE12<FILE1

   READ FILE2

END-IF

END-PARA-1.


#	DB2 Cobol restart logic or how to handle millions of record from file to load into db2 table.

