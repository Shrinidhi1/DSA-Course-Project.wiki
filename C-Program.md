# Main code
#include<stdio.h>
 
#include<stdlib.h>

struct product
{
    char name[15];
    int productNo;
    float cost;
    char color[5];
    int quantity;
    char brand[10];
    float rating;
    char size[5];
};

struct mainproduct
{
    char name[15];
    struct product prod;
};

struct category
{
    char name[15];
    struct mainproduct MP;
};

struct discount
{
    char name[15];
    float percent;
};

int main()
{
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
                                        printf("\n Incorrect Choice");
                                        break;
                }
        }
        return 0;
}