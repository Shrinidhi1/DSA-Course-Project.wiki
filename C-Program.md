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

EA elec[100];
int count1 = 0;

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

CA cloth[100];
int count2 = 0;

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

FN furn[100];
int count3 = 0;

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

SF sport[100];
int count4 = 0;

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
    struct cart *next;
}CART;

void load_from_file();
void menu();
void electronics();
void clothing();
void furniture();
void sports();
void healthcare();
void grocery();
void search();
void displayCart();
void addToCart();
void sort1(); 
void sort2();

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
        sort1(elec[], elec[].productNo);
    }

    else if( choice1 == 2)
    {
        sort2(elec[], elec[].rating);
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
            for(i=0; i<count1; i++)
            {
                if( elec[i].type == 1 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count1; i++)
            {
               if( elec[i].type == 1 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<count1; i++)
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
            for(i=0; i<count1; i++)
            {
                if( elec[i].type == 2 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count1; i++)
            {
               if( elec[i].type == 2 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<count1; i++)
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
            for(i=0; i<count1; i++)
            {
                if( elec[i].type == 3 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count1; i++)
            {
               if( elec[i].type == 3 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<count1; i++)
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
            for(i=0; i<count1; i++)
            {
                if( elec[i].type == 4 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count1; i++)
            {
               if( elec[i].type == 4 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<count1; i++)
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
            for(i=0; i<count1; i++)
            {
                if( elec[i].type == 5 && elec[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count1; i++)
            {
               if( elec[i].type == 5 && elec[i].price > pr1 && elec[i].price < pr2)
                printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nInfo: %s\n", elec[count1].name, elec[count1].productNo, elec[count1].price, elec[count1].brand, elec[count1].rating, elec[count1].extra );
            }
                  
        }

        else
        {
            for(i=0; i<count1; i++)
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
            for(j=0; j<count1; j++)
            {
                if(elec[j].productNo == pNo)
                  addToCart(elec[j].name, pNo, elec[j].price);
            }
        }
        else
            menu();
    }
    }
}

void clothing()
{

}

void furniture()
{

}

void sports()
{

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
        sort1(heal[], heal[].productNo);
    }

    else if( choice1 == 2)
    {
        sort2(heal[], heal[].rating);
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 1 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 1 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );           
            }
                  
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 2 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );              
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 2 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }    
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 3 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 3 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
                  
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 4 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 4 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }
                  
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 5 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 5 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 6 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 6 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 7 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 7 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(i=0; i<count5; i++)
            {
                if( heal[i].type == 8 && heal[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count5; i++)
            {
               if( heal[i].type == 8 && heal[i].price > pr1 && heal[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nColor: %s\nBrand: %s\nRating: %f\n", heal[count5].name, heal[count5].productNo, heal[count5].price, heal[count5].color, heal[count5].brand, heal[count5].rating );            
            }       
        }

        else
        {
            for(i=0; i<count5; i++)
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
            for(j=0; j<count5; j++)
            {
                if(heal[j].productNo == pNo)
                  addToCart(heal[j].name, pNo, heal[j].price);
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
        sort1(groc[], groc[].productNo);
    }

    else if( choice1 == 2)
    {
        sort2(groc[], groc[].rating);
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
            for(i=0; i<count6; i++)
            {
                if( groc[i].type == 1 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count6; i++)
            {
               if( groc[i].type == 1 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
                  
        }

        else
        {
            for(i=0; i<count6; i++)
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
            for(i=0; i<count6; i++)
            {
                if( groc[i].type == 2 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count6; i++)
            {
               if( groc[i].type == 2 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
                  
        }

        else
        {
            for(i=0; i<count6; i++)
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
            for(i=0; i<count6; i++)
            {
                if( groc[i].type == 3 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count6; i++)
            {
               if( groc[i].type == 3 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }
                  
        }

        else
        {
            for(i=0; i<count6; i++)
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
            for(i=0; i<count6; i++)
            {
                if( groc[i].type == 4 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count6; i++)
            {
               if( groc[i].type == 4 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }    
        }

        else
        {
            for(i=0; i<count6; i++)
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
            for(i=0; i<count6; i++)
            {
                if( groc[i].type == 5 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count6; i++)
            {
               if( groc[i].type == 5 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }       
        }

        else
        {
            for(i=0; i<count6; i++)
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
            for(i=0; i<count6; i++)
            {
                if( groc[i].type == 6 && groc[i].brand == bname)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }   
        }

        else if(choice2 == 2)
        {
            for(i=0; i<count6; i++)
            {
               if( groc[i].type == 6 && groc[i].price > pr1 && groc[i].price < pr2)
                  printf("Name: %s\nProduct No: %d\nPrice: %f\nBrand: %s\nRating: %f\nQuantity: %s\n", groc[count6].name, groc[count6].productNo, groc[count6].price, groc[count6].brand, groc[count6].rating, groc[count6].quantity );
            }       
        }

        else
        {
            for(i=0; i<count6; i++)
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
            for(j=0; j<count1; j++)
            {
                if(groc[j].productNo == pNo)
                  addToCart(groc[j].name, pNo, groc[j].price);
            }
        }
        else
            menu();
    }
}

void search()
{
    
}

void displayCart()
{

}

void addToCart()
{

}

void sort1()
{

}

void sort2()
{

}

