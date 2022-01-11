# Main code
#include<stdio.h>
#include<stdlib.h>

typedef struct Electronics
{
    char name[20];
    char productNo;
    float price;
    char brand[10];
    float rating;
    char extra[20];
}EA;

typedef struct Clothing
{
    char name[15];
    int productNo;
    float price;
    char color[5];
    char brand[10];
    float rating;
    char size[5];
    char user[5];
}CA;

typedef struct Furniture
{
    char name[15];
    int productNo;
    float price;
    char color[5];
    char brand[10];
    float rating;
    char size[5];
}FN;

typedef struct Sports
{
    char name[15];
    int productNo;
    float price;
    char color[5];
    char brand[10];
    float rating;
    char size[5];
}SF;

typedef struct Healthcare
{
    char name[15];
    int productNo;
    float price;
    char color[5];
    char brand[10];
    float rating;
    char size[5];
    char extra[20];
}HC;

typedef struct Grocery
{
    char name[15];
    int productNo;
    float price;
    char brand[10];
    float rating;
    char quantity[5];
    char extra[20];
}GR;

typedef struct discount
{
    char name[15];
    float percent;
}DSC;

typedef struct cart
{
    char productName[15];
    int productNo;
    float price;
}CART;


int main()
{
    load_from_file();
    int choice;
    printf("----------------AMAZON----------------\n");
    printf("Earth's most customer centric company\n");
    printf("---------------Categories-------------");
    printf("\n1. Electronic Appliances");
    printf("\n2. Clothing and Accessories");
    printf("\n3. Furniture");
    printf("\n4. Sports and Fitness");
    printf("\n5. Healthcare and Cosmetics");
    printf("\n6. Grocery");
    printf("\n7. Search product");
    printf("\n8. Exit");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);
    switch(choice)
                {
                        case 1:
                                        
                                        break;
                        case 2:
                                        
                                        break;
                        case 3:
                                        
                                        break;
                        case 4:
                                        
                                        break;
                        case 5:
                                        
                                        break;
                        case 6:
                                        
                                        break;
                        case 7:
                                        
                                        break;

                        case 8:
                                        exit(0);
                                        break;

                        default:
                                        printf("\nIncorrect Choice");
                                        break;
                }
    return 0;
}

void load_from_file()
{
    FILE *fp;

    // Open the file in read mode
    fp = fopen("All_Products.txt", "r");

    // Check if the file was successfully opened
    if (fp == NULL)
    {
        printf("File Not found\n");
        return;
    }
}