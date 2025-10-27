
#include <stdio.h>

int main() {
    int Age,rn,u,l;
    char name[10];
    printf("\t\tWelcome!!\n Lets start your fitness journey \n================================\nEnter your name:");
    scanf("%s",&name);
    printf("Enter your age:");
    scanf("%d",&Age);
    printf("Rate your daily run time in 1-10:");
    scanf("%d",&rn);
    printf("Rate your upper body strength in 1-10:");
    scanf("%d",&u);
    printf("Rate your lower body strength in 1-10:");
    scanf("%d",&l);
    int sum=rn+u+l;
    int avg=sum/3;
    if(avg>=8)
    {
        printf("\n\nEXELENT");
    }
    else if(avg>=6 && avg<8)
    {
        printf("\n\nVERY GOOD");
    }
    else if(avg>=5 && avg<6)
    {
        printf("\n\nCan do better Good");
    }
    else if(avg>=3 && avg<5)
    {
        printf("\n\nNot bad");
    }
    else if(avg>=1 && avg<3)
    {
        printf("\n\nGet up from bed");
    }
}
