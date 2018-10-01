**//FIND LARGEST NUMBER AMONG 3 NUMBERS**

static int findLargest(int num1, int num2, int num3){

       if(num1>num2 && num1>num3){
         return num1;
       }else if(num2>num1 && num2>num3){
       return num2;
       }else{
       return num3;
       }
}
	   
	   
**//FIND SECOND LARGEST NUMBER AMONG 3 NUMBERS**

static int findSecond(int num1,int num2,int num3){
       
if(num1>num2 && num2>num3){         
return num2;
 }

else if(num2>num3 && num3>num1){

return num3;
}

else{

return num1;
       }

    }

**//FIND LARGEST NUMBER AMONG 7 NUMBERS**

       static int findLargest(int num1,int num2,int num3,int num4,int num5,int num6,int num7){
       if(num1>num2 && num1>num3 && num1>num4 && num1>num5 && num1>num6 && num1>num7){
         return num1;
       }else if(num2>num1 && num2>num3 && num2>num4 && num2>num5 && num2>num6 && num2>num7 ){
          return num2;
       }else if(num3>num1 && num3>num4 && num3>num5 && num3>num6 && num3>num7){
       return num3;
       }else if(num4>num1 && num4>num2 && num4>num3 && num4>num5 && num4>num6 && num4>num7){
     return num4;
       }else if(num5>num1 && num5>num2 && num5>num3 && num5>num4 && num5>num6 && num5>num7){
     return num5;
       }else if(num6>num1 && num6>num2 && num6>num3 && num6>num4 && num6>num5 && num6>num7){
        return num6;
       }else if(num7>num1 && num7>num2 && num7>num3 && num7>num4 && num7>num6 && num7>num5){
       return num7;
       }
	   }



**//PRINT NUMBERS FROM 1 TO N, BUT IF THE NUMBER IS MULTIPLE OF 3 THEN PRINT "FIZZ" AND IF THE NUMBER IS MULTIPLE OF 5 THEN PRINT "BUZZ". BUT IF THE NUMBER IS MULTIPLE OF BOTH 3 AND 5 THEN PRINT ONLY "FIZZBUZZ".**

static String print(int[] num){

String message="";

for(int i =0;i<num.length;i++){

if(num[i]%3==0){

message "FIZZ";
}

if(num[i]%5==0){

message= "BUZZ";
}

if(num[i]%3==0 && num[i]%5==0){
           
message="FIZZBUZZ";
           }

       }
}
return message;
}

**//CHECK IF A NUMBER IS NEGATIVE, POSITIVE OR ZERO.**

static String checkNumber(int num){

String message="";

if(num>0){

message=num+" is positive";
}
else if(num<0){
      
message=num+" is negative");
     }
else{
       
message=num+" is zero");
     }
	 
return message;
	 }

**//CHECK IF A NUMBER IS EVEN OR ODD**

static String evenOdd(int num){
	
String message="";

if(num%2==0){
         
message=num+" is even";
     }

else{
      
message=num+" is odd";
     } 
	 
return message;
}

**//CHECK IF A YEAR IS LEAP YEAR OR NOT**

static String leapYear(int year){
        
boolean leap = false;

String message="";
        
if(year % 4 == 0)
        {
            
if( year % 100 == 0)
            {
                
// year is divisible by 400, hence the year is a leap year               
if ( year % 400 == 0){
                    
leap = true;
                }
else{
                    
leap = false;
            }
            }
            
else
                
leap = true;
        }
        
else
            
leap = false;

        
if(leap){
           
message=year + " is a leap year.");
		}
        
else{
            
message=year + " is not a leap year.");
		}
		
return message;
}

**//FIND LARGEST NUMBER FROM AN ARRAY OF NUMBERS**

static int largestNumber(int[] num){
 
int largest =num[0];
        
        
for (int i = 0; i < num.length; i++) {
 			
if (num[i] > largest) {
								
largest = num[i];
 
			} 
    }
	
return largest;
}
       

**//FIND SECOND LARGEST NUMBER FROM AN ARRAY OF NUMBERS**

static int secondLargestNumber(int[] num){
        
int largest =num[0],secondLargest=num[0];
        
        
for (int i = 0; i < num.length; i++) {
 
			
if (num[i] > largest) {
				
secondLargest = largest;
				
largest = num[i];
 
			} 
else if (num[i] > secondLargest) {
				
secondLargest = num[i];
 
			}
    }
	
return secondLargest;
}
       
		
**//FIND IF A NUMBER IS PRESENT IN AN ARRAY OF NUMBERS**

static String findNumber(int[] row,int num){
	

        String present="";
        for(int i=1;i<row.length;i++)
     {
         if(num==row[i]){
        present="is present";
         }else{
            present="is not present";
         }
     }
	 return present;
}
      
		 
**//FIND NUMBER OF OCCURRENCES OF A NUMBER IN AN ARRAY OF NUMBERS**

static int findOccurrence(int[] row,int num){
int res = 0; 
        
 for(int i=0;i<row.length;i++)
     {
        if (num == row[i]){ 
          res++; 
        }


     }
         return res;
} 

**//FIND THE NUMBER IN AN ARRAY OF NUMBERS WITH MAXIMUM OCCURRENCES**

static int findOccurrence(int[] row){

        int max = 0;
        int x=0;
        for (int i = 1; i < row.length; i++) {
            int num = 0;
            for (int j = 0; j < row.length; j++) {
                if (row[i] == row[j]) {
                    num++;
                }

            }
            if (num > max) {
                max = num;
                x = row[i];
            }
        }
       return x;
}

**//FIND NUMBER OF SPACES IN A SENTENCE**

static int findSpace(String str){

       int spaceCount = 0;
for (char c : str.toCharArray()) {
    if (c == ' ') {
         spaceCount++;
    }
}
       return spaceCount;
}
	
**//FIND NUMBER OF WORDS IN A SENTENCE**

static int findWord(String str){
		
       
int spaceCount = 0;


for (char c : str.toCharArray()) {
    

if (c == ' ') {
         

spaceCount++;
    }
}


int numOfWord=spaceCount+1;


return numOfWord;
        }
		
**//REPLACE ALL SPACES IN A SENTENCE WITH UNDERSCORE**

static String repalceSpace(String str){

String newStr="";

for (char c : str.toCharArray()) {
    
if (c == ' ') {
     
newStr =  str.replace(' ', '_');
    }
}

    
return newStr;
}
		
**//SORT AN ARRAY OF NUMBERS IN ASCENDING ORDER**

static int[] sort(int[] num){
		
        
int temp;
        
or (int i = 0; i < num.length; i++) {
            
for (int x = 0; x < num.length; x++) {

                
if (num[i] < num[x]) {
                    
temp = num[i];
                    
num[i] = num[x];
                    
num[x] = temp;
                }
            }

        }
		
return num;
		}

**//FIND ALL EVEN NUMBERS FROM AN ARRAY OF NUMBERS**

static void findEven(int[] num){

        
        for (int i = 0; i < num.length; i++) {
            if(num[i]%2==0){
                System.out.println(num[i]+" is an even number");
            }
            }
}
		
**//GENERATE FIBONACCI SERIES FROM 1 TO N**

static void fibonaci(int n){

 int t1=0,t2=1;

        
while (t1 <= n)
        {
            
System.out.print(t1 + " + ");

            
int sum = t1 + t2;
            
t1 = t2;
            
t2 = sum;
        }
	}
	
**//REVERSE A STRING**

static String reverseString(String name){

       String reverse ="";
    
       
for(int i=name.length()-1;i>=0;i--){
       
reverse =reverse +name.charAt(i);
       }
        
return reverse;
}
	
**//CONVERT NUMERIC STRING VALUE TO NUMBER LIKE "1234" -> 1234**

static int convert(String name){
		
    
int p= Integer.parseInt(name);
        
return p;
}	 

**//FIND THE MAXIMUM DIFFERENCE BETWEEN TWO CONSECUTIVE ITEMS IN AN ARRAY OF NUMBERS**

static void difference(int[] num){
 
       
for(int i=0;i<=num.length;i++){
           
if(i==6){
           
break;
           }
else{
                
int dif =num[i] - num[i+1];
               
System.out.println(num[i]+"-"+num[i+1]+"="+dif);
           }
       }
}

**//COUNT NUMBER OF DIGITS IN A NUMBER**

static int countNumber(int num1){

 int count = 0, num1 = 34522;

        
while(num1 != 0)
        {
            
// num = num/10
            
num1 /= 10;
           
 ++count;
        }

       
return count;
}

**//CALCULATE SUM OF DIGITS IN A NUMBER**

static int calSum(int number){

 int sum=0,last=0;
 
while(number > 0)
        {
            
last = number % 10;
            
sum = sum + last;
            
            
number= number / 10;
             
        }
        
return sum;
}	
**//FIND SUM OF ALL ODD NUMBERS BETWEEN 1 TO N**

static int calSum(int[] array){

int sum =0;

for(int i=0;i<array.length;i++){
	
	
if(array[i]%2!=0){
		
sum =sum+array[i];
	}
}
return sum;
}

**//SWAP FIRST & LAST DIGIT OF A NUMBER**

static int swap(int number){ 

 
String myNum =String.valueOf(number);
 
String output ="";
 
if(myNum.length()==1){
 
output=myNum;
 }
else{
 
char first =myNum.charAt(0);
 
char myLast =myNum.charAt(myNum.length()-1);
 
String remains =myNum.substring(1, myNum.length()-1);
 
output =myLast+remains+first;
  
	 
int newNumber =Integer.parseInt(output);
	 
return newNumber;
 }

**//CHECK IF AN ALPHABET IS VOWEL OR CONSONANT**

static String alphabet(char letter){
 
String message="";
 
 
switch(letter){
     
case 'A':case'a':
         
message="Is Vowel";
         
break;
     
case 'E':case 'e':
         
message="Is Vowel";
         
break;
          
case 'I':case 'i':
         
message="Is Vowel";
         
break;
          
case 'O':case 'o':
         
message="Is Vowel";
         
break;
          
case 'U':case 'u':
         
message="Is Vowel";
         
break;
         
default:
             
message="Is Consonant";
             
break;
         
 }
  
return message;
}
		
**//REVERSE A NUMBER**

static int reverseNumber(int number1){


int m=0,number1=1237,a=0,x=0;
    
m = number1;
        
while(number1 > 0)
        {
            
x = number1 % 10;
            
a = a * 10 + x;
            
number1 = number1 / 10;
        }
      
return a;
}

**//SQUARE STAR PATTERN**

static void squareStar(int row){
	
        
for (int i = 0; i < row; i++) {
            
for (int j = 0; j <row; j++) {
                
System.out.print("*");
            }
            
System.out.println();
        }
}
	
**//HOLLOW SQUARE STAR PATTERN**

static void hollowSquare(int row){

        
for (int i = 0; i < row; i++) {
            
for (int j = 0; j <row; j++) {
                
if(i==0 || i==4){
                
System.out.print("*");
            }
else if(j==0 || j==4){
                
System.out.print("*"+"   ");
                        }
else{
                  
System.out.print("");
            }
            }
            
System.out.println();
        }
}
	
**//HOLLOW SQUARE STAR PATTERN WITH DIAGONAL**

static void hollowSquareStar(int row){

        
for(int i=1;i<=row;i++)
     {
         
for(int j=1;j<=row;j++)
         {
             
if(i==j ||i==1 || i ==row || j==1 || j==row||i*2==j||i/2==j){
              
System.out.print("*");
             }
else{
              
System.out.print(" ");
             }
             
         }
         
System.out.println("");
     }
}

**//RHOMBUS STAR PATTERN**

static void rhombusStar(int row){

        
for(int i=1;i<=row;i++)
     {
         
for(int j=i;j<row;j++)
         {
             
System.out.print(" ");
         }
         
for(int j=1;j<=row;j++)
         {
             
System.out.print("*");
         }
         
System.out.println("");
     }
}
 
**//HOLLOW RHOMBUS STAR PATTERN**

static void hollowRhombus(int row){

     
        
for(int i=1;i<=row;i++)
     {
         
for(int j=i;j<row;j++)
         {
             
System.out.print(" ");
         }
         
for(int j=1;j<=row;j++)
         {
             
if(i==1 || i ==row || j==1 || j==row){
              
System.out.print("*");
             }else{
              System.out.print(" ");}

         }
         System.out.println("");
     }
} 

**//MIRRORED RHOMBUS STAR PATTERN**

static void mirroredRhombus(int row){

     int num2=0;
        
for(int i=1;i<=row;i++)
     {
         
for(int j=0;j<num2;j++)
         {
             
System.out.print(" ");
         }
         
num2++;
         
for(int j=1;j<=row;j++)
         {
             
              
System.out.print("*");
            

         }
         
System.out.println("");
     }
}

**//HOLLOW MIRRORED RHOMBUS STAR PATTERN**

static void hollowMirroredRhombus(int row){

     int num2=0;
        for(int i=1;i<=row;i++)
     {
         for(int j=0;j<num2;j++)
         {
             System.out.print(" ");
         }
         num2++;
         for(int j=1;j<=row;j++)
         {
             if(i==1 || i ==row || j==1 || j==row){
              System.out.print("*");
             }else{
              System.out.print(" ");}

         }
         System.out.println("");
     }
} 

**//RIGHT TRIANGLE STAR PATTERN**

static void rightTriangle(int row){

        
for(int i=1;i<=row;i++)
     {
        
for(int j=1;j<=i;j++)
         {
            
 System.out.print("*");
         }
         
System.out.println("");
	 }
}

**//HOLLOW RIGHT TRIANGLE STAR PATTERN**

static void hollowRightTriangle(int row){

        
for(int i=1;i<=row;i++)
     {
         
for(int j=1;j<=i;j++)
         {
            
if(i==row||j==1||j==i){
             
System.out.print("*");
             }
else{
             
System.out.print(" ");
             }
             
         }
         
System.out.println("");
	 }

**//MIRRORED RIGHT TRIANGLE STAR PATTERN**

static void mirroredRightTriangle(int row){

        
for(int i=1;i<=row;i++)
     {
         
for(int j=i;j<row;j++)
         {
             
System.out.print(" ");
         }
         
for(int j=1;j<=i;j++)
         {
             
System.out.print("*");
         }
         
System.out.println("");
     }
 }

**//HOLLOW MIRRORED RIGHT TRIANGLE STAR PATTERN**

static void hollowMirrpredRightTriangle(int row){

        
for(int i=1;i<=row;i++)
     {
         
for(int j=i;j<row;j++)
         {
             
System.out.print(" ");
         }
         for(int j=1;j<=i;j++)
         {
            
if(i==row||j==1||j==i){
             
System.out.print("*");
             }
else{
             
System.out.print(" ");
             }
         }
         
System.out.println("");
	 }
}

**//INVERTED RIGHT TRIANGLE STAR PATTERN**

static void invertedRightTriangle(int row){

        
for(int i=row;i>=1;i--)
     {
         
         for(int j=1;j<=i;j++)
         {
           
             System.out.print("*");
            
         }
         System.out.println("");
	 }
}
		 
**//HOLLOW INVERTED RIGHT TRIANGLE STAR PATTERN**

static void hollowInvertedRightTraingle(int row){

        
for(int i=row;i>=1;i--)
     {
         
         for(int j=1;j<=i;j++)
         {
           
if(i==row||j==1||j==i){
             
System.out.print("*");
           }
else{
             
System.out.print(" ");
           }
            
         }
         
System.out.println("");
	 }
}

**//INVERTED MIRRORED RIGHT TRIANGLE STAR PATTERN**

static void invertedMirroredRightTriangle(int row){

        
for(int i=row;i>=1;i--)
     {
         
for(int j=i;j<row;j++)
         {
             
System.out.print(" ");
         }
         
for(int j=1;j<=i;j++)
         {
           
             
System.out.print("*");
            
         }
         
System.out.println("");
	 }
}

**//HOLLOW INVERTED MIRRORED RIGHT TRIANGLE STAR PATTERN**

static void hollowInvertedMirroredRightTriangle(int row){

        
for(int i=row;i>=1;i--)
     {
         
for(int j=i;j<row;j++)
         {
             
System.out.print(" ");
         }
         
for(int j=1;j<=i;j++)
         {
            
if(i==row||j==1||j==i){
             
System.out.print("*");
             }
else{
             
System.out.print(" ");
             }
         }
         
System.out.println("");
	 }
}
	 
**//PYRAMID STAR PATTERN**	

	static void pyramid(int row){

       int k = 2*row - 2; 
   
        for (int i=0; i<row; i++) 
        { 
            for (int j=0; j<k; j++) 
            { 
                System.out.print(" "); 
            } 
            k = k - 1; 
            for (int j=0; j<=i; j++ ) 
            { 
                System.out.print("* "); 
            } 
            System.out.println(); 
		}
	}
			
**//HOLLOW PYRAMID STAR PATTER**N
	
static void hollowPyramid(int row){
			
        
for (int i = 1; i <= row; i++)
        {
         
            
for (int j = i; j < row; j++) {
                System.out.print(' ');
            }
            
for (int k = 1; k < 2*i; k++)
            {
             
                
if (i == row || (k == 1 || k == 2*i - 1)) {
                    
System.out.print('*');
                }
                
else {
                    
System.out.print(' ');
                }
            }
            
            
System.out.println(); 
}
}
			
**//INVERTED PYRAMID STAR PATTERN**

static void invertedPyramid(int row){
        
for (int i = row; i >= 1; i--)
        {
            for (int j = row; j > i; j--) {
                System.out.print(' ');
            }

           
            for (int k = 1; k < 2*i; k++) {
                System.out.print('*');
            }
            System.out.println(); 
		}
}
		
**//HOLLOW INVERTED PYRAMID STAR PATTERN**

static void hollowInvertedPyramid(int row){   
      
 for (int i = row; i >= 1; i--)
        {
            for (int j = row; j > i; j--) {
                System.out.print(' ');
            }
            for (int k = 1; k < 2*i; k++) {
            
                if (i == row || (k == 1 || k == 2*i - 1)) {
                    System.out.print('*');
                }
                else {
                    System.out.print(' ');
                }
            }

           
            System.out.println(); 
		}
}

			
**//HALF DIAMOND STAR PATTERN**

static void halfDiamondStar(int row){

     
for(int i=1;i<=row;i++)
     {
         
for(int j=1;j<=i;j++)
         {
             
System.out.print("*");
         }
         
System.out.println("");
     } 
 
for(int i=row;i>=1;i--)
     {
         
for(int j=1;j<i;j++)
         {
             
System.out.print("*");
         }
         
System.out.println("");
     } 
          
            
System.out.println(); 
}
			
**//MIRRORED HALF DIAMOND STAR PATTERN**
			
static void mirroredHalfDiamond(int row){
 
for(int i=1;i<=row;i++)
     {
         
for(int j=i;j<row;j++)
         {
             
System.out.print(" ");
         }
         
for(int j=1;j<=i;j++)
         {
             
System.out.print("*");
         }
         
System.out.println("");
     } 
 
for(int i=row;i>=1;i--)
     {
         
for(int j=i;j<=row;j++)
         {
             
System.out.print(" ");
         }
         
for(int j=1;j<i;j++)
         {
             
System.out.print("*");
         }
            
            
System.out.println(); 
	 }
}


