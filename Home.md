
# Code to convert alphabet to morse code
`
#include<stdio.h> <br>
#include<string.h> <br>
#define delay 10 <br>

void high() <br>
{ <br>
    printf("\nHIGH\t");<br>
} <br>
void low() <br>
{ <br>
    printf("\nLOW\t"); <br>
} <br>
void space() <br>
{ <br>
    printf("\nSPACE\t"); <br>
} <br>
void main() <br>
{ <br>
    char ch[100],b;
    int count=0;
    int l,i;

    scanf("%s",&ch);
    printf("%s",ch);
    l=strlen(ch);

for(i=0;i<l;i++) <br>
{ <br>
    b=ch[i];
    switch(b)
      {
        case 'a': <br>
        {
          low();
          high();
          space();
          break;
        } <br>
        case 'b': <br>
        {
          high();
          low();
          low();
          low();
          space();
          break;
        } <br>
         case 'c': <br>
        { <br>
          high();
          low();
          high();
          low();
          space();
          break;
        } <br>
         case 'd': <br>
        { <br>
          high();
          low();
          low();
          space();
          break;
        } <br>
         case 'e':
        { <br>
          low();
          space();
          break;
        } <br>
         case 'f': <br>
        { <br>
          low();
          low();
          high();
          low();
          space();
          break;
        } <br>
         case 'g': <br>
        { <br>
          high();
          high();
          low();
          space();
          break;
        } <br>
         case 'h': <br>
        { <br>
          low();
          low();
          low();
          low();
          space();
          break;
        } <br>
         case 'i': <br>
        { <br>
          low();
          low();
          space();
          break;
        } <br>
         case 'j':
        { <br>
          low();
          high();
          high();
          high();
          space();
          break;
        } <br>
         case 'k': <br>
        { <br>
          high();
          low();
          high();
          space();
          break;
        } <br>
         case 'l': <br>
        { <br>
          low();
          high();
          low();
          low();
          space();
          break;
        } <br>
         case 'm': <br>
        { <br>
          high();
          high();
          space();
          break;
        } <br>
         case 'n': <br>
        { <br>
          high();
          low();
          space();
          break;
        } <br>
         case 'o': <br>
        { <br>
          high();
          high();
          high();
          space();
          break;
        } <br>
         case 'p': <br>
        { <br>
          low();
          high();
          high();
          low();
          space();
          break;
        } <br>
         case 'q': <br>
        { <br>
          high();
          high();
          low();
          high();
          space();
          break;
        } <br>
         case 'r': <br>
        { <br>
          low();
          high();
          low();
          space();
          break;
        } <br>
         case 's': <br>
        { <br>
          low();
          low();
          low();
          space();
          break;
        } <br>
         case 't': <br>
        { <br>
          high();
          space();
          break;
        } <br>
         case 'u': <br>
        { <br>
          low();
          low();
          high();
          space();
          break;
        } <br>
         case 'v': <br>
        { <br>
          low();
          low();
          low();
          high();
          space();
          break;
        } <br>
         case 'w': <br>
        { <br>
          low();
          high();
          high();
          space();
          break;
        } <br>
         case 'x': <br>
        { <br>
          high();
          low();
          low();
          high();
          space();
          break;
        } <br>
         case 'y':  <br>
        { <br>
          high();
          low();
          high();
          high();
          space();
          break;
        } <br>
         case 'z': <br>
        { <br>
          high();
          high();
          low();
          low();
          space();
          break;
        } <br>
        default : printf("ERROR"); <br>
            break;
      } <br>
} <br>
} <br>
 `