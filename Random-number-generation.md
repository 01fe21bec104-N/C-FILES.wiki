#include<stdio.h>

#include<stdlib.h>

void main()

{
    FILE *fp;
    int a;
    fp=fopen("array.txt","w");

    for(int i=0;i<100;i++)
    {
        a=rand();
        a=a%100;
        fprintf(fp,"%d ",a);
    }

    fclose(fp);
}