//To find the index of the pattern

#include<stdio.h>
int check(char str[100], char pat[100])
{
    int count;
    int l1=strlen(str);
    int l2=strlen(pat);
    int max=l1-l2+1;
    //printf("%d",max);
    for(int i=1;i<=max;i++)
    {

        int flag=1;
        for(int j=1;j<=l2&&flag==1;j++)
        {
            if(pat[j]!=str[j+i-1])
            {
                flag=0;
            }
                    if(flag==1)
        {
            return i;

        }
        }


    }

}
int main()
{
    char str[100],pat[100];
    printf("Enter the main string\n");
    gets(str);
    printf("Enter the pattern string\n");
    gets(pat);
    int cond=check(str,pat);
    printf("The index is %d",cond);

}
