#include<stdio.h>
#include<stdlib.h>
#include<string.h>

typedef struct Electronics
{
    char name[20];
    int productNo;
    float price;
    char brand[10];
    float rating;
    char extra[30];
    int type;
}EA;

EA elec[200];
int count1 = 0;
EA found1[100];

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
    int type;
}CA;

CA cloth[200];
int count2 = 0;
CA found2[100];

typedef struct Furniture
{
    char name[15];
    int productNo;
    float price;
    char color[5];
    char brand[10];
    float rating;
    char size[5];
    int type;
}FN;

FN furn[200];
int count3 = 0;
FN found3[100]; 

typedef struct Sports
{
    char name[15];
    int productNo;
    float price;
    char color[5];
    char brand[10];
    float rating;
    char extra[25];
    int type;
}SF;

SF sport[200];
int count4 = 0;
SF found4[100];

typedef struct Healthcare
{
    char name[15];
    int productNo;
    float price;
    char color[5];
    char brand[10];
    float rating;
    int type;
}HC;

HC heal[100];
int count5 = 0;
HC found5[100];

typedef struct Grocery
{
    char name[15];
    int productNo;
    float price;
    char brand[10];
    float rating;
    char quantity[5];
    int type;
}GR;

GR groc[100];
int count6 = 0;
GR found6[100];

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
    char brand[15];
    struct cart *next;
}CART;

CART *start = NULL;

void load_from_file();
void menu();
void electronics();
void clothing();
void furniture();
void sports();
void healthcare();
void grocery();
void swap_elec(EA *x,EA *y);
void sort_elec1(EA a[], int);
void sort_elec2(EA a[], int);
void swap_cloth(CA *x,CA *y);
void sort_cloth1(CA a[], int);
void sort_cloth2(CA a[], int);
void swap_furn(FN *x,FN *y);
void sort_furn1(FN a[], int);
void sort_furn2(FN a[], int);
void swap_sport(SF *x,SF *y);
void sort_sport1(SF a[], int);
void sort_sport2(SF a[], int);
void swap_heal(HC *x,HC *y);
void sort_heal1(HC a[], int);
void sort_heal2(HC a[], int);
void swap_groc(GR *x,GR *y);
void sort_groc1(GR a[], int);
void sort_groc2(GR a[], int);
void search();
void displayCart();
void addToCart(char *, int, float, char *);
void display();

int main()
{
    load_from_file();
    printf("----------------AMAZON----------------\n");
    printf("Earth's most customer centric company\n");
    menu();
    return 0;
}

void load_from_file()
{
    FILE *fp1;

    // Open the file in read mode
    fp1 = fopen("electronics.txt", "r");

    // Check if the file was successfully opened
    if (fp1 == NULL)
    {
        printf("File Not found\n");
        return;
    }

    // Until the end of the file, read all the file data
    while(!feof(fp1))
    {
        fscanf(fp1,"%[^\n]s%[^\n]d%[^\n]f%[^\n]s%[^\n]f%[^\n]s%[^\n]d", elec[count1].name, &elec[count1].productNo, &elec[count1].price, elec[count1].brand, &elec[count1].rating, elec[count1].extra, &elec[count1].type );
        count1 ++;
    }
    count1 --;
    fclose(fp1);

    FILE *fp2;

    // Open the file in read mode
    fp2 = fopen("clothing.txt", "r");

    // Check if the file was successfully opened
    if (fp2 == NULL)
    {
        printf("File Not found\n");
        return;
    }

    // Until the end of the file, read all the file data
    while(!feof(fp2))
    {
        fscanf(fp2,"%[^\n]s%[^\n]d%[^\n]f%[^\n]s%[^\n]s%[^\n]f%[^\n]s%[^\n]s%[^\n]d", cloth[count2].name, &cloth[count2].productNo, &cloth[count2].price, cloth[count2].color, cloth[count2].brand, &cloth[count2].rating, cloth[count2].size, cloth[count2].user, &cloth[count2].type );
        count2 ++;
    }
    count2 --;
    fclose(fp2);

    FILE *fp3;

    // Open the file in read mode
    fp3 = fopen("furniture.txt", "r");

    // Check if the file was successfully opened
    if (fp3 == NULL)
    {
        printf("File Not found\n");
        return;
    }

    // Until the end of the file, read all the file data
    while(!feof(fp3))
    {
        fscanf(fp3,"%[^\n]s%[^\n]d%[^\n]f%[^\n]s%[^\n]s%[^\n]f%[^\n]s%[^\n]d", furn[count3].name, &furn[count3].productNo, &furn[count3].price, furn[count3].color, furn[count3].brand, &furn[count3].rating, furn[count3].size, &furn[count3].type );
        count3 ++;
    }
    count3 --;
    fclose(fp3);

    FILE *fp4;

    // Open the file in read mode
    fp4 = fopen("sports.txt", "r");

    // Check if the file was successfully opened
    if (fp4 == NULL)
    {
        printf("File Not found\n");
        return;
    }

    // Until the end of the file, read all the file data
    while(!feof(fp4))
    {
        fscanf(fp4,"%[^\n]s%[^\n]d%[^\n]f%[^\n]s%[^\n]s%[^\n]f%[^\n]s%[^\n]d", sport[count4].name, &sport[count4].productNo, &sport[count4].price, sport[count4].color, sport[count4].brand, &sport[count4].rating, sport[count4].extra, &sport[count4].type );
        count4 ++;
    }
    count4 --;
    fclose(fp4);

    FILE *fp5;

    // Open the file in read mode
    fp5 = fopen("healthcare.txt", "r");

    // Check if the file was successfully opened
    if (fp5 == NULL)
    {
        printf("File Not found\n");
        return;
    }

    // Until the end of the file, read all the file data
    while(!feof(fp5))
    {
        fscanf(fp5,"%[^\n]s%[^\n]d%[^\n]f%[^\n]s%[^\n]s%[^\n]f%[^\n]d", heal[count5].name, &heal[count5].productNo, &heal[count5].price, heal[count5].color, heal[count5].brand, &heal[count5].rating, &heal[count5].type );
        count5 ++;
    }
    count5 --;
    fclose(fp5);

    FILE *fp6;

    // Open the file in read mode
    fp6 = fopen("grocery.txt", "r");

    // Check if the file was successfully opened
    if (fp6 == NULL)
    {
        printf("File Not found\n");
        return;
    }

    // Until the end of the file, read all the file data
    while(!feof(fp6))
    {
        fscanf(fp6,"%[^\n]s%[^\n]d%[^\n]f%[^\n]s%[^\n]f%[^\n]s%[^\n]d", groc[count6].name, &groc[count6].productNo, &groc[count6].price, groc[count6].brand, &groc[count6].rating, groc[count6].quantity, &groc[count6].type);
        count6 ++;
    }
    count6 --;
    fclose(fp6);

}

void menu()
{
    int choice;
    printf("---------------Categories-------------");
    printf("\n1. Electronic Appliances");
    printf("\n2. Clothing and Accessories");
    printf("\n3. Furniture");
    printf("\n4. Sports and Fitness");
    printf("\n5. Healthcare and Cosmetics");
    printf("\n6. Grocery");
    printf("\n7. Search product");
    printf("\n8. Cart");
    printf("\n9. Exit");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);
    switch(choice)
                {
                        case 1:        
                                        electronics();
                                        break;
                        case 2:
                                        clothing();
                                        break;
                        case 3:
                                        furniture();
                                        break;
                        case 4:
                                        sports();
                                        break;
                        case 5:
                                        healthcare();
                                        break;
                        case 6:
                                        grocery();
                                        break;
                        case 7:
                                        search();
                                        break;
                        case 8:
                                        displayCart();
                                        break;
                        case 9:
                                        exit(0);
                                        break;

                        default:
                                        printf("\nIncorrect Choice");
                                        break;
                }
}

void electronics()
{
    int choice, i, j, choice1, choice2, choice3, pNo;
    float pr1, pr2;
    char bname[10];

    printf("----------Sub-Categories--------");
    printf("\n1. Laptops and Desktops");
    printf("\n2. Headphones and Speakers");
    printf("\n3. Mobiles");
    printf("\n4. Gaming accessories");
    printf("\n5. Styling devices");
    printf("\n6. Main menu");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    if( choice == 6)
        menu();

    else
    {
    printf("--------Sorting Criteria--------");
    printf("\n1. Latest Arrival");
    printf("\n2. Rating");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice1);

    printf("-------Filter------");
    printf("\n1. Brand");
    printf("\n2. Price Range");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice2);

    if( choice1 == 1)
    {
        sort_elec1(elec, count1);
    }

    else if( choice1 == 2)
    {
        sort_elec2(elec, count1);
    }

    else
        exit(0);

    if( choice2 == 1)
    {
        printf("Enter the brand name: ");
        scanf("%s", bname);
    }
    
    else if( choice2 == 2)
    {
        printf("Enter the price range: ");
        scanf("%f %f", &pr1, &pr2);
    }

    else
       exit(0);
    
    if( choice == 1)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count1; i++)
            {
                if( elec[i].type == 1 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count1; i++)
            {
               if( elec[i].type == 1 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<= count1; i++)
            {
                if(elec[i].type == 1)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
        }
    }

    else if( choice == 2)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count1; i++)
            {
                if( elec[i].type == 2 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count1; i++)
            {
               if( elec[i].type == 2 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<= count1; i++)
            {
                if(elec[i].type == 2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
        }
    }

    else if( choice == 3)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count1; i++)
            {
                if( elec[i].type == 3 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count1; i++)
            {
               if( elec[i].type == 3 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<= count1; i++)
            {
                if(elec[i].type == 3)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
        }
    }

    else if( choice == 4)
    {
        if( choice2 == 4)
        {
            for(i=0; i<= count1; i++)
            {
                if( elec[i].type == 4 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count1; i++)
            {
               if( elec[i].type == 4 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<= count1; i++)
            {
                if(elec[i].type == 4)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
        }
    }

    else
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count1; i++)
            {
                if( elec[i].type == 5 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count1; i++)
            {
               if( elec[i].type == 5 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<= count1; i++)
            {
                if(elec[i].type == 5)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
        }

        printf("Press 1 to add product to cart, 0 for main menu");
        scanf("%d", &choice3);

        if(choice3 == 1)
        {
            printf("Enter productNo to add to cart: ");
            scanf("%d", &pNo);
            for(j=0; j<= count1; j++)
            {
                if(elec[j].productNo == pNo)
                  addToCart(elec[j].name, pNo, elec[j].price, elec[j].brand);
            }
        }
        else
            menu();
    }
    }
}

void clothing()
{
    int choice, i, j, choice1, choice2, choice3, pNo;
    float pr1, pr2;
    char bname[10], color[10];

    printf("----------Sub-Categories--------");
    printf("\n1. Tops and dresses");
    printf("\n2. T-shirts and shirts");
    printf("\n3. Suits and Blazers");
    printf("\n4. Sarees, Kurtas and more");
    printf("\n5. Bottom Wear");
    printf("\n6. Jackets and coats");
    printf("\n7. Boots, Casuals, Flipflops and more");
    printf("\n8. Bags");
    printf("\n9. Watches, Wallets and Sunglasses");
    printf("\n10. Jewellery");
    printf("\n11. Main menu");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    if( choice == 11)
        menu();

    else
    {
    printf("--------Sorting Criteria--------");
    printf("\n1. Latest Arrival");
    printf("\n2. Rating");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice1);

    printf("-------Filter------");
    printf("\n1. Brand");
    printf("\n2. Price Range");
    printf("\n3. Color");
    printf("\n4. None");
    printf("\nEnter choice: ");
    scanf("%d", choice2);

    if( choice1 == 1)
    {
        sort_cloth1(cloth, count2);
    }

    else if( choice1 == 2)
    {
        sort_cloth2(cloth, count2);
    }

    else
        exit(0);

    if( choice2 == 1)
    {
        printf("Enter the brand name: ");
        scanf("%s", bname);
    }

    else if( choice2 == 2)
    {
        printf("Enter the price range: ");
        scanf("%f %f", &pr1, &pr2);
    }

    else if( choice2 == 3)
    {
        printf("Enter the color: ");
        scanf("%s", color);
    }

    else
       exit(0);

    if( choice == 1)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 1 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 1 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }
        else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 1 && cloth[i].color == color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 1)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }

    else if( choice == 2)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 2 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 2 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }
         else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 2 && cloth[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }

    else if( choice == 3)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 3 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 3 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }
         else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 3 && cloth[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 3)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }

    else if( choice == 4)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 4 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 4 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }
         else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 4 && cloth[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(elec[i].type == 4)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }

    else if( choice == 5)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 5 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 5 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }

         else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 5 && cloth[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 5)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }

    else if( choice == 6)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 6 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 6 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }

        else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 6 && cloth[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 6)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }
    
    else if( choice == 7)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 7 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 7 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }
        else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 7 && cloth[i].color == color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 7)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }

    else if( choice == 8)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 8 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 8 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }

        }
        
        else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 8 && cloth[i].color == color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 8)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }
     
    else if( choice == 9)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 9 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 9 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 9 && cloth[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 9)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }

    else
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count2; i++)
            {
                if( cloth[i].type == 10 && cloth[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 10 && cloth[i].price > pr1 && cloth[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
        
        else if(choice2 == 3)
        {
            for(i=0; i<= count2; i++)
            {
               if( cloth[i].type == 10 && cloth[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }

        else
        {
            for(i=0; i<= count2; i++)
            {
                if(cloth[i].type == 10)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", cloth[count2].name, cloth[count2].productNo, cloth[count2].price, cloth[count2].color, cloth[count2].brand, cloth[count2].rating, cloth[count2].size, cloth[count2].user );
            }
        }
    }
        printf("Press 1 to add product to cart, 0 for main menu");
        scanf("%d", &choice3);

        if(choice3 == 1)
        {
            printf("Enter productNo to add to cart: ");
            scanf("%d", &pNo);
            for(j=0; j<= count2; j++)
            {
                if(cloth[j].productNo == pNo)
                  addToCart(cloth[j].name, pNo, cloth[j].price, cloth[j].brand);
            }
        }

        else
            menu();
    }
}

void furniture()
{
    int choice, i, j, choice1, choice2, choice3, pNo;
    float pr1, pr2;
    char bname[10],color[10];

    printf("----------Sub-Categories--------");
    printf("\n1. Mattresses");
    printf("\n2. Dining sets");
    printf("\n3. Sofas and recliners");
    printf("\n4. Beds");
    printf("\n5. Chairs, Tables and office desks");
    printf("\n6. Main menu");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    if( choice == 6)
        menu();

    else
    {
    printf("--------Sorting Criteria--------");
    printf("\n1. Latest Arrival");
    printf("\n2. Rating");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice1);

    printf("-------Filter------");
    printf("\n1. Brand");
    printf("\n2. Price Range");
    printf("\n3. Color");
    printf("\n4. None");
    printf("\nEnter choice: ");
    scanf("%d", choice2);

    if( choice1 == 1)
    {
        sort_furn1(furn, count3);
    }

    else if( choice1 == 2)
    {
        sort_furn2(furn, count3);
    }
     
    else
        exit(0);

    if( choice2 == 1)
    {
        printf("Enter the brand name: ");
        scanf("%s", bname);
    }

    else if( choice2 == 2)
    {
        printf("Enter the price range: ");
        scanf("%f %f", &pr1, &pr2);
    }
    else if( choice2 == 3)
    {
        printf("Enter the color: ");
        scanf("%s", color);
    }

    else
       exit(0);

    if( choice == 1)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count3; i++)
            {
                if( furn[i].type == 1 && furn[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 1 && furn[i].price > pr1 && furn[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }
        
        else if(choice2 == 3)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 1 && furn[i].color == color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }
        else
        {
            for(i=0; i<= count3; i++)
            {
                if(furn[i].type == 1)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }
    }

    else if( choice == 2)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count3; i++)
            {
                if( furn[i].type == 2 && furn[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 2 && furn[i].price > pr1 && furn[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else if(choice2 == 3)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 2 && furn[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else
        {
            for(i=0; i<= count3; i++)
            {
                if(furn[i].type == 2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }
    }

    else if( choice == 3)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count3; i++)
            {
                if( furn[i].type == 3 && furn[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 3 && furn[i].price > pr1 && furn[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }

        }

        else if(choice2 == 3)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 3 && furn[i].color == color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else
        {
            for(i=0; i<= count3; i++)
            {
                if(furn[i].type == 3)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }
    }

    else if( choice == 4)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count3; i++)
            {
                if( furn[i].type == 4 && furn[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 4 && furn[i].price > pr1 && furn[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }

        }
        else if(choice2 == 3)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 4 && furn[i].color==color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else
        {
            for(i=0; i<= count3; i++)
            {
                if(furn[i].type == 4)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }
    }

    else
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count3; i++)
            {
                if( furn[i].type == 5 && furn[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 5 && furn[i].price > pr1 && furn[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else if(choice2 == 3)
        {
            for(i=0; i<= count3; i++)
            {
               if( furn[i].type == 5 && furn[i].color == color)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }

        else
        {
            for(i=0; i<= count3; i++)
            {
                if(elec[i].type == 5)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", furn[count1].name, furn[count1].productNo, furn[count1].price, furn[count1].color, furn[count1].brand, furn[count1].rating, furn[count1].size );
            }
        }
    }
        printf("Press 1 to add product to cart, 0 for main menu");
        scanf("%d", &choice3);

        if(choice3 == 1)
        {
            printf("Enter productNo to add to cart: ");
            scanf("%d", &pNo);
            for(j=0; j<count1; j++)
            {
                if(elec[j].productNo == pNo)
                  addToCart(furn[j].name, pNo, furn[j].price, furn[j].brand);
            }
        }
        else
            menu();

    }
}

void sports()
{
    int choice, i, j, choice1, choice2, choice3, pNo;
    float pr1, pr2;
    char bname[10];

    printf("----------Sub-Categories--------");
    printf("\n1. Balls and Bats");
    printf("\n2. Nets and Racquets");
    printf("\n3. Elbow pads and Gloves");
    printf("\n4. Skating shoes");
    printf("\n5. Treadmills");
    printf("\n6. Dumbells");
    printf("\n7. Skipping ropes");
    printf("\n8. Main menu");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    if( choice == 8)
        menu();

    else
    {
    printf("--------Sorting Criteria--------");
    printf("\n1. Latest Arrival");
    printf("\n2. Rating");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice1);

    printf("-------Filter------");
    printf("\n1. Brand");
    printf("\n2. Price Range");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice2);

    if( choice1 == 1)
    {
        sort_sport1(sport, count5);
    }

    else if( choice1 == 2)
    {
        sort_sport2(sport, count5);
    }

    else
        exit(0);

    if( choice2 == 1)
    {
        printf("Enter the brand name: ");
        scanf("%s", bname);
    }

    else if( choice2 == 2)
    {
        printf("Enter the price range: ");
        scanf("%f %f", &pr1, &pr2);
    }

    else
       exit(0);

    if( choice == 1)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( sport[i].type == 1 && sport[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( sport[i].type == 1 && sport[i].price > pr1 && sport[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(sport[i].type == 1)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }
    }

    else if( choice == 2)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( sport[i].type == 2 && sport[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( sport[i].type == 2 && sport[i].price > pr1 && sport[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(sport[i].type == 2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }
    }

    else if( choice == 3)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( sport[i].type == 3 && sport[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( sport[i].type == 3 && sport[i].price > pr1 && sport[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(sport[i].type == 3)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }
    }

    else if( choice == 4)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( sport[i].type == 4 && sport[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count1; i++)
            {
               if( sport[i].type == 4 && sport[i].price > pr1 && sport[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(sport[i].type == 4)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }
    }

    else if( choice == 5)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( sport[i].type == 5 && sport[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( sport[i].type == 5 && sport[i].price > pr1 && sport[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(sport[i].type == 5)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }
    }

    else if( choice == 6)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( sport[i].type == 6 && sport[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( sport[i].type == 6 && sport[i].price > pr1 && sport[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(sport[i].type == 6)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }
    }

    else
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( sport[i].type == 7 && sport[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( sport[i].type == 7 && sport[i].price > pr1 && sport[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }

        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(sport[i].type == 7)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", sport[count1].name, &sport[count1].productNo, &sport[count1].price, sport[count1].color, sport[count1].brand, sport[count1].rating, sport[count1].extra );
            }
        }
    }

        printf("Press 1 to add product to cart, 0 for main menu");
        scanf("%d", &choice3);

        if(choice3 == 1)
        {
            printf("Enter productNo to add to cart: ");
            scanf("%d", &pNo);
            for(j=0; j<= count5; j++)
            {
                if(sport[j].productNo == pNo)
                  addToCart(sport[j].name, pNo, sport[j].price, sport[j].brand);
            }
        }
        else
            menu();
    }
}

void healthcare()
{
    int choice, i, j, choice1, choice2, choice3, pNo;  
    float pr1, pr2;
    char bname[10];

    printf("----------Sub-Categories--------");
    printf("\n1. Facial steamer");
    printf("\n2. Slimming Oil");
    printf("\n3. Gels");
    printf("\n4. Skin Care and Creams");
    printf("\n5. Lotions");
    printf("\n6. Lipsticks");
    printf("\n7. Nail polishes");
    printf("\n8. Hair Colourants and Sprays");
    printf("\n9. Main menu");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    if( choice == 9)
        menu();

    else
    {
    printf("--------Sorting Criteria--------");
    printf("\n1. Latest Arrival");
    printf("\n2. Rating");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice1);

    printf("-------Filter------");
    printf("\n1. Brand");
    printf("\n2. Price Range");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice2);

    if( choice1 == 1)
    {
        sort_heal1(heal, count5);
    }

    else if( choice1 == 2)
    {
        sort_heal2(heal, count5);
    }

    else
        exit(0);

    if( choice2 == 1)
    {
        printf("Enter the brand name: ");
        scanf("%s", bname);
    }
    
    else if( choice2 == 2)
    {
        printf("Enter the price range: ");
        scanf("%f %f", &pr1, &pr2);
    }

    else
       exit(0);  

    if( choice == 1)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 1 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 1 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );           
            }
                  
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 1)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

    else if( choice == 2)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 2 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );              
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 2 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }    
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

    else if( choice == 3)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 3 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 3 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }                 
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 3)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

    else if( choice == 4)
    {
        if( choice2 == 4)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 4 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 4 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
                  
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 4)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

    else if( choice == 5)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 5 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 5 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 5)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

    else if( choice == 6)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 6 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 6 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 6)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

    else if( choice == 7)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 7 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 7 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 7)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

    else
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count5; i++)
            {
                if( heal[i].type == 8 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count5; i++)
            {
               if( heal[i].type == 8 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<= count5; i++)
            {
                if(heal[i].type == 8)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
        }
    }

        printf("Press 1 to add product to cart, 0 for main menu");
        scanf("%d", &choice3);

        if(choice3 == 1)
        {
            printf("Enter productNo to add to cart: ");
            scanf("%d", &pNo);
            for(j=0; j<= count5; j++)
            {
                if(heal[j].productNo == pNo)
                  addToCart(heal[j].name, pNo, heal[j].price, heal[j].brand);
            }
        }
        else
            menu();
    }
}

void grocery()
{
    int choice, i, j, choice1, choice2, choice3, pNo;  
    float pr1, pr2;
    char bname[10];

    printf("----------Sub-Categories--------");
    printf("\n1. Grains");
    printf("\n2. Dairy products");
    printf("\n3. Dry fruits");
    printf("\n4. Snacks");
    printf("\n5. Drinks");
    printf("\n6. Bread and Bakery");
    printf("\n7. Main menu");
    printf("\nEnter your choice: ");
    scanf("%d", &choice);

    if( choice == 7)
        menu();

    else
    {
    printf("--------Sorting Criteria--------");
    printf("\n1. Latest Arrival");
    printf("\n2. Rating");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice1);

    printf("-------Filter------");
    printf("\n1. Brand");
    printf("\n2. Price Range");
    printf("\n3. None");
    printf("\nEnter choice: ");
    scanf("%d", choice2);

    if( choice1 == 1)
    {
        sort_groc1(groc, count6);
    }

    else if( choice1 == 2)
    {
        sort_groc2(groc, count6);
    }

    else
        exit(0);

    if( choice2 == 1)
    {
        printf("Enter the brand name: ");
        scanf("%s", bname);
    }
    
    else if( choice2 == 2)
    {
        printf("Enter the price range: ");
        scanf("%f %f", &pr1, &pr2);
    }

    else
       exit(0);  

    if( choice == 1)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count6; i++)
            {
                if( groc[i].type == 1 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count6; i++)
            {
               if( groc[i].type == 1 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
                  
        }

        else
        {
            for(i=0; i<= count6; i++)
            {
                if(groc[i].type == 1)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
        }
    }

    else if( choice == 2)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count6; i++)
            {
                if( groc[i].type == 2 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count6; i++)
            {
               if( groc[i].type == 2 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
                  
        }

        else
        {
            for(i=0; i<= count6; i++)
            {
                if(groc[i].type == 2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
        }
    }

    else if( choice == 3)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count6; i++)
            {
                if( groc[i].type == 3 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count6; i++)
            {
               if( groc[i].type == 3 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
                  
        }

        else
        {
            for(i=0; i<= count6; i++)
            {
                if(groc[i].type == 3)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
        }
    }

    else if( choice == 4)
    {
        if( choice2 == 4)
        {
            for(i=0; i<= count6; i++)
            {
                if( groc[i].type == 4 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count6; i++)
            {
               if( groc[i].type == 4 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }    
        }

        else
        {
            for(i=0; i<= count6; i++)
            {
                if(groc[i].type == 4)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
        }
    }

    else if( choice == 5)
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count6; i++)
            {
                if( groc[i].type == 5 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count6; i++)
            {
               if( groc[i].type == 5 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }       
        }

        else
        {
            for(i=0; i<= count6; i++)
            {
                if(groc[i].type == 5)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
        }
    }

    else 
    {
        if( choice2 == 1)
        {
            for(i=0; i<= count6; i++)
            {
                if( groc[i].type == 6 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<= count6; i++)
            {
               if( groc[i].type == 6 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }       
        }

        else
        {
            for(i=0; i<= count6; i++)
            {
                if(groc[i].type == 6)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
        }
    }

        printf("Press 1 to add product to cart, 0 for main menu");
        scanf("%d", &choice3);

        if(choice3 == 1)
        {
            printf("Enter productNo to add to cart: ");
            scanf("%d", &pNo);
            for(j=0; j<= count1; j++)
            {
                if(groc[j].productNo == pNo)
                  addToCart(groc[j].name, pNo, groc[j].price, groc[j].brand);
            }
        }
        else
            menu();
    }
}

void sort_elec1(EA a[], int count)
{
    int i, j, max, index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1; j<= count; j++)
        {
            if(a[j].productNo > a[index].productNo)
            {
                index=j;
            }
        }
        EA temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.extra,a[i].extra);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].extra,a[index].extra);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].extra,temp.extra);
        a[index].type=temp.type;
    }
}

void sort_elec2(EA a[], int count)
{
    int i,j,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].rating>a[index].rating)
            {
                index=j;
            }
        }
        EA temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.extra,a[i].extra);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].extra,a[index].extra);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].extra,temp.extra);
        a[index].type=temp.type;
    }
}

void sort_cloth1(CA a[], int count)
{
    int i,j,max,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].productNo>a[index].productNo)
            {
                index=j;
            }
        }
        CA temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.size,a[i].user);
        strcpy(temp.user,a[i].user);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].size,a[index].size);
        strcpy(a[i].user,a[index].user);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].size,temp.size);
        strcpy(a[index].user,temp.user);
        a[index].type=temp.type;
    }
}

void sort_cloth2(CA a[], int count)

{
    int i,j,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].rating>a[index].rating)
            {
                index=j;
            }
        }
        CA temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.size,a[i].user);
        strcpy(temp.user,a[i].user);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].size,a[index].size);
        strcpy(a[i].user,a[index].user);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].size,temp.size);
        strcpy(a[index].user,temp.user);
        a[index].type=temp.type;
    }
}

void sort_furn1(FN a[], int count)
{
    int i,j,max,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].productNo>a[index].productNo)
            {
                index=j;
            }
        }
        FN temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].size,a[index].size);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].size,temp.size);
        a[index].type=temp.type;
    }
}

void sort_furn2(FN a[], int count)
{
    int i,j,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].rating>a[index].rating)
            {
                index=j;
            }
        }
        FN temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].size,a[index].size);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].size,temp.size);
        a[index].type=temp.type;
    }
}

void sort_sport1(SF a[], int count)
{
    int i,j,max,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].productNo>a[index].productNo)
            {
                index=j;
            }
        }
        SF temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.extra,a[i].extra);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].extra,a[index].extra);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].extra,temp.extra);
        a[index].type=temp.type;
    }
}

void sort_sport2(SF a[], int count)
{
    int i,j,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].rating>a[index].rating)
            {
                index=j;
            }
        }
        SF temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.extra,a[i].extra);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].extra,a[index].extra);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].extra,temp.extra);
        a[index].type=temp.type;
    }
}

void sort_heal1(HC a[], int count)
{
    int i,j,max,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].productNo>a[index].productNo)
            {
                index=j;
            }
        }
        HC temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        a[index].type=temp.type;
    }
}

void sort_heal2(HC a[],int count)
{
    int i,j,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].rating>a[index].rating)
            {
                index=j;
            }
        }
        HC temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.color,a[i].color);
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].color,a[index].color);
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].color,temp.color);
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        a[index].type=temp.type;
    }
}

void sort_groc1(GR a[], int count)
{
    int i,j,max,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].productNo>a[index].productNo)
            {
                index=j;
            }
        }
        GR temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.quantity,a[i].quantity);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].quantity,a[index].quantity);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].quantity,temp.quantity);
        a[index].type=temp.type;
    }
}

void sort_groc2(GR a[], int count)
{
    int i,j,index;
    for(i=0;i<=count-1;i++)
    {
        index=i;
        for(j=j+1;j<=count;j++)
        {
            if(a[j].rating>a[index].rating)
            {
                index=j;
            }
        }
        GR temp;
        strcpy(temp.name,a[i].name);
        temp.productNo=a[i].productNo;
        temp.price=a[i].price;
        strcpy(temp.brand,a[i].brand);
        temp.rating=a[i].rating;
        strcpy(temp.quantity,a[i].quantity);
        temp.type=a[i].type;
        
        strcpy(a[i].name,a[index].name);
        a[i].productNo=a[index].productNo;
        a[i].price=a[index].price;
        strcpy(a[i].brand,a[index].brand);
        a[i].rating=a[index].rating;
        strcpy(a[i].quantity,a[index].quantity);
        a[i].type=a[index].type;
        
        strcpy(a[index].name,temp.name);
        a[index].productNo=temp.productNo;
        a[index].price=temp.price;
        strcpy(a[index].brand,temp.brand);
        a[index].rating=temp.rating;
        strcpy(a[index].quantity,temp.quantity);
        a[index].type=temp.type;
    }
}

void search()
{
    char input[50], t[300], p[50];  
    int i=0, num=0, j, k, flag, z1=0, z2=0, z3=0, z4=0, z5=0, z6=0, pNo, choice;
    int t_size1, t_size2, t_size3, t_size4, t_size5, t_size6, p_size;
    printf("\nEnter the product name : ");
    scanf("%[^\n]s", input);

    for(i=0;i <= count1;i++)
    {
        flag = 0;
        t_size1 = strlen(elec[i].name);
        p_size = strlen(input);
        for(j=0; j < t_size1 - p_size; j++)
        {
            k=0;
            while((k < p_size) && (input[k] == (elec[i].name)[j+k]))
            {
                k=k+1;
            }
            if(k == p_size)
            {
                strcpy(found1[z1].name, elec[i].name);
                found1[z1].productNo = elec[i].productNo;
                found1[z1].price = elec[i].price;
                strcpy(found1[z1].brand, elec[i].brand);
                found1[z1].rating = elec[i].rating;
                strcpy(found1[z1].extra, found1[z1].extra);
                z1++;
                break;
            }
        }
    }
    z1--;
    printf("\n\n");

    if(z1==-1)
    {
        exit(0);
    }

    else
    {
    printf("\n\nRESULTS :\n");
    for(i=0; i <= z1; i++)
    {
        printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", found1[z1].name, found1[z1].productNo, found1[z1].price, found1[z1].brand, found1[z1].rating, found1[z1].extra );
    }

    printf("Press 1 to add product to cart, 0 for main menu");
    scanf("%d", &choice);

    if(choice == 1)
    {
        printf("Enter productNo to add to cart: ");
        scanf("%d", &pNo);
        for(j=0; j<= z1; j++)
        {
            if(found1[j].productNo == pNo)
            addToCart(found1[j].name, pNo, found1[j].price, found1[j].brand);
        }
    }

    else
        menu();
    }

    for(i=0; i <= count2; i++)
    {
        flag =0;
        t_size2 = strlen(cloth[i].name);
        for(j=0; j< t_size2 - p_size; j++)
        {
            k=0;
            while((k < p_size) && (input[k] == (cloth[i].name)[j+k]))
            {
                k = k + 1;
            }
            if(k == p_size)
            {
                strcpy(found2[z2].name, cloth[i].name);
                found2[z2].productNo = cloth[i].productNo;
                found2[z2].price = cloth[i].price;
                strcpy(found2[z2].color, cloth[i].color);
                strcpy(found2[z2].brand, cloth[i].brand);
                found2[z2].rating = cloth[i].rating;
                strcpy(found2[z2].size, cloth[i].size);
                strcpy(found2[z2].user, cloth[i].user);
                z2++;
                break;
            }
        }
    }
    z2--;
    printf("\n\n");
    if(z2==-1)
    {
        exit(0);
    }

    else
    {
    printf("\n\nRESULTS :\n");
    for(i=0; i <= z2; i++)
    {
        printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\nUser: %s\n", found2[z2].name, found2[z2].productNo, found2[z2].price, found2[z2].color, found2[z2].brand, found2[z2].rating, found2[z2].size, found2[z2].user );
    }

    printf("Press 1 to add product to cart, 0 for main menu");
    scanf("%d", &choice);

    if(choice == 1)
    {
        printf("Enter productNo to add to cart: ");
        scanf("%d", &pNo);
        for(j=0; j<= z2; j++)
        {
            if(found2[j].productNo == pNo)
            addToCart(found2[j].name, pNo, found2[j].price, found2[j].brand);
        }
    }

    else
        menu();    
    }

    for(i=0; i <= count3; i++)
    {
        flag=0;
        t_size3 = strlen(furn[i].name);
        for(j=0; j< t_size3 -p_size; j++)
        {
            k=0;
            while((k < p_size) && (input[k] == (furn[i].name)[j+k]))
            {
                k=k+1;
            }
            if(k == p_size)
            {
                strcpy(found3[z3].name, furn[i].name);
                found3[z3].productNo = furn[i].productNo;
                found3[z3].price = furn[i].price;
                strcpy(found3[z3].color, furn[i].color);
                strcpy(found3[z3].brand, furn[i].brand);
                found3[z3].rating = furn[i].rating;
                strcpy(found3[z3].size, furn[i].size);
                z3++;
                break;
            }
        }
    }
    z3--;
    printf("\n\n");
    if(z3==-1)
    {
        exit(0);
    }

    else
    {
    printf("\n\nRESULTS :\n");
    for(i=0; i <= z3; i++)
    {
        printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nSize: %s\n", found3[z3].name, found3[z3].productNo, found3[z3].price, found3[z3].color, found3[z3].brand, found3[z3].rating, found3[z3].size );
    }
    printf("Press 1 to add product to cart, 0 for main menu");
    scanf("%d", &choice);

    if(choice == 1)
    {
        printf("Enter productNo to add to cart: ");
        scanf("%d", &pNo);
        for(j=0; j<= z3; j++)
        {
            if(found3[j].productNo == pNo)
            addToCart(found3[j].name, pNo, found3[j].price, found3[j].brand);
        }
    }

    else
        menu();
    }
    
    for(i=0;i <= count4;i++)
    {
        flag=0;
        t_size4 = strlen(sport[i].name);
        for(j=0; j< t_size4 - p_size; j++)
        {
            k=0;
            while((k < p_size) && (input[k] == (sport[i].name)[j+k]))
            {
                k=k+1;
            }
            if(k == p_size)
            {
                strcpy(found4[z4].name, sport[i].name);
                found4[z4].productNo = sport[i].productNo;
                found4[z4].price = sport[i].price;
                strcpy(found4[z4].color, sport[i].color);
                strcpy(found4[z4].brand, sport[i].brand);
                found4[z4].rating = sport[i].rating;
                strcpy(found4[z4].extra, sport[i].extra);                
                z4++;
                break;
            }
        }
    }
    z4--;
    printf("\n\n");
    if(z4==-1)
    {
        exit(0);
    }

    else
    {
    printf("\n\nRESULTS :\n");
    for(i=0; i <= z4; i++)
    {
        printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\nInfo: %s\n", found4[z4].name, found4[z4].productNo, found4[z4].price, found4[z4].color, found4[z4].brand, found4[z4].rating, found4[z4].extra );
    }

    printf("Press 1 to add product to cart, 0 for main menu");
    scanf("%d", &choice);

    if(choice == 1)
    {
        printf("Enter productNo to add to cart: ");
        scanf("%d", &pNo);
        for(j=0; j<= z4; j++)
        {
            if(found4[j].productNo == pNo)
            addToCart(found4[j].name, pNo, found4[j].price, found4[j].brand);
        }
    }

    else
        menu(); 
    }

    for(i=0; i <= count5; i++)
    {
        flag=0;
        t_size5 = strlen(heal[i].name);
        for(j=0; j< t_size5 - p_size; j++)
        {
            k=0;
            while((k < p_size) && (input[k] == (heal[i].name)[j+k]))
            {
                k=k+1;
            }
            if(k == p_size)
            {
                strcpy(found5[z5].name, heal[i].name);
                found5[z5].productNo = heal[i].productNo;
                found5[z5].price = heal[i].price;
                strcpy(found5[z5].color, heal[i].color);
                strcpy(found5[z5].brand, heal[i].brand);
                found5[z5].rating = heal[i].rating;
                z5++;
                break;
            }
        }
    }
    z5--;
    printf("\n\n");
    if(z5==-1)
    {
        exit(0);
    }

    else
    {
    printf("\n\nRESULTS :\n");
    for(i=0; i <= z5; i++)
    {
        printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", found5[z5].name, found5[z5].productNo, found5[z5].price, found5[z5].color, found5[z5].brand, found5[z5].rating );
    }

    printf("Press 1 to add product to cart, 0 for main menu");
    scanf("%d", &choice);

    if(choice == 1)
    {
        printf("Enter productNo to add to cart: ");
        scanf("%d", &pNo);
        for(j=0; j<= z5; j++)
        {
            if(found5[j].productNo == pNo)
            addToCart(found5[j].name, pNo, found5[j].price, found5[j].brand);
        }
    }

    else
        menu();
    }

    for(i=0; i <= count6; i++)
    {
        flag=0;
        t_size6 = strlen(groc[i].name);
        for(j=0; j< t_size6 - p_size; j++)
        {
            k=0;
            while((k < p_size) && (input[k]==(groc[i].name)[j+k]))
            {
                k=k+1;
            }
            if(k == p_size)
            {
                strcpy(found6[z6].name, groc[i].name);
                found6[z6].productNo = groc[i].productNo;
                found6[z6].price = groc[i].price;
                strcpy(found6[z6].brand, groc[i].brand);
                found6[z6].rating = groc[i].rating;
                strcpy(found6[z6].quantity, groc[i].quantity);
                z6++;
                break;
            }
        }
    }
    z6--;
    printf("\n\n");
    if(z6 == -1)
    {
        exit(0);
    }

    else
    {
    printf("\n\nRESULTS :\n");
    for(i=0; i<= z6; i++)
    {
        printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", found6[z6].name, found6[z6].productNo, found6[z6].price, found6[z6].brand, found6[z6].rating, found6[z6].quantity );
    }

    printf("Press 1 to add product to cart, 0 for main menu");
    scanf("%d", &choice);

    if(choice == 1)
    {
        printf("Enter productNo to add to cart: ");
        scanf("%d", &pNo);
        for(j=0; j<= z6; j++)
        {
            if(found6[j].productNo == pNo)
            addToCart(found6[j].name, pNo, found6[j].price, found6[j].brand);
        }
    }

    else
        menu();
    }

    if( z1 == -1 && z2 == -1 && z3 == -1 && z4 == -1 && z5 == -1 && z6 == -1 )
    {
        printf("\nNO RESULTS\n");
    }
}

void displayCart()
{
    int choice;
    CART *ptr;
    if(start == NULL)
    {
        printf("\nCart is empty");
        return;
    }
    else
    {
        ptr = start;
        printf("\nCart products are: ");
        while(ptr!=NULL)
        {
            printf("\nName: %s", ptr->productName);
            printf("\nPNumber: %d", ptr->productNo);
            printf("\nPrice: %f", ptr->price);
            printf("\nBrand: %s", ptr->brand);
            ptr=ptr->next ;
        }

        printf("\n To order the products, press 1. To continue shopping, press 0");
        scanf("%d", &choice);

        if( choice == 1)
        {
            discount();
        }

        else
        {
            menu();
        }
    }
}

void addToCart(char name[20], int pNo, float price, char brand[15])
{
    CART *temp,*ptr;
    temp = (CART *) malloc(sizeof(CART *));
    int item;     
    if(ptr == NULL)  
    {  
        printf("\nOVERFLOW");     
    }  
    else  
    {  
        strcpy(ptr->productName, name);
        ptr->productNo = pNo;
        ptr->price = price; 
        strcpy(ptr->brand, brand);

        if(start == NULL)  
        {  
            ptr -> next = NULL;  
            start = ptr;  
            printf("\nNode inserted");  
        }  
        else  
        {  
            temp = start;  
            while (temp -> next != NULL)  
            {  
                temp = temp -> next;  
            }  
            temp->next = ptr;  
            ptr->next = NULL;  
            printf("\nNode inserted");  
          
        }  
    }  
}

void discount()
{

}