
# Code to convert alphabet to morse code
` #include<stdio.h>
#include<string.h>
#define delay 10
void high()
{
    printf("\nHIGH\t");
}

void low()
{
    printf("\nLOW\t");

}

void space()
{
    printf("\nSPACE\t");
}


void main()
{
    char ch[100],b;

    int count=0;
    int l,i;
    scanf("%s",&ch);
printf("%s",ch);
l=strlen(ch);

for(i=0;i<l;i++)
{
    b=ch[i];




    switch(b)
      {
        case 'a':
        {
          low();
          high();
          space();
          break;
        }
        case 'b':
        {
          high();
          low();
          low();
          low();
          space();
          break;
        }
         case 'c':
        {
          high();
          low();
          high();
          low();
          space();
          break;
        }
         case 'd':
        {
          high();
          low();
          low();
          space();
          break;
        }
         case 'e':
        {
          low();
          space();
          break;
        }
         case 'f':
        {
          low();
          low();
          high();
          low();
          space();
          break;
        }
         case 'g':
        {
          high();
          high();
          low();
          space();
          break;
        }
         case 'h':
        {
          low();
          low();
          low();
          low();
          space();
          break;
        }
         case 'i':
        {
          low();
          low();
          space();
          break;
        }
         case 'j':
        {
          low();
          high();
          high();
          high();
          space();
          break;
        }
         case 'k':
        {
          high();
          low();
          high();
          space();
          break;
        }
         case 'l':
        {
          low();
          high();
          low();
          low();
          space();
          break;
        }
         case 'm':
        {
          high();
          high();
          space();
          break;
        }
         case 'n':
        {
          high();
          low();
          space();
          break;
        }
         case 'o':
        {
          high();
          high();
          high();
          space();
          break;
        }
         case 'p':
        {
          low();
          high();
          high();
          low();
          space();
          break;
        }
         case 'q':
        {
          high();
          high();
          low();
          high();
          space();
          break;
        }
         case 'r':
        {
          low();
          high();
          low();
          space();
          break;
        }
         case 's':
        {
          low();
          low();
          low();
          space();
          break;
        }
         case 't':
        {
          high();
          space();
          break;
        }
         case 'u':
        {
          low();
          low();
          high();
          space();
          break;
        }
         case 'v':
        {
          low();
          low();
          low();
          high();
          space();
          break;
        }
         case 'w':
        {
          low();
          high();
          high();
          space();
          break;
        }
         case 'x':
        {
          high();
          low();
          low();
          high();
          space();
          break;
        }
         case 'y':
        {
          high();
          low();
          high();
          high();
          space();
          break;
        }
         case 'z':
        {
          high();
          high();
          low();
          low();
          space();
          break;
        }

        default : printf("ERROR");
            break;

      }

}
}
 `