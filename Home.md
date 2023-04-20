
#include<stdio.h>

int r1,c1,r2,c2;

int a[10][10],b[10][10],c[10][10];

main()

{
    printf("enter r and c\n");

    scanf("%d%d%d%d",&r1,&c1,&r2,&c2);

     read1();
    read2();
    display1();
    display2();
     if(c1==r2)
    {
        mul();
        display();
    }
    else
    {
        printf("not possible");
    }


}

void read1()

{
    printf("enter 1st matrix ele\n");

    for(int i=0;i<r1;i++)

    {
        for(int j=0;j<c1;j++)

        {
            scanf("%d",&a[i][j]);
        }
    }

}

void read2()

{
    printf("enter 2nd matrix ele\n");

for(int i=0;i<r2;i++)

    {
        for(int j=0;j<c2;j++)

        {
            scanf("%d",&b[i][j]);
        }
    }
}

void display1()

{
   for(int i=0;i<r1;i++)

    {
        for(int j=0;j<c1;j++)

        {
            printf("%d ",a[i][j]);
        }

        printf("\n");
    }
}

void display2()

{
   for(int i=0;i<r2;i++)

    {
        for(int j=0;j<c2;j++)
    {
         printf("%d ",b[i][j]);
     }
     printf("\n");
    }
}

void display()
{
   for(int i=0;i<r1;i++)

    {
        for(int j=0;j<c2;j++)

        {
            printf("%d ",c[i][j]);
        }

        printf("\n");
    }
}
void mul()

{

   for(int i=0;i<r1;i++)
    {

        for(int j=0;j<c2;j++)

        {
             c[i][j]=0;

            for(int k=0;k<r2;k++)

            {
                c[i][j]=c[i][j]+a[i][k]*b[k][j];
            }


        }
}
printf("matrix after multiplication\n");

}