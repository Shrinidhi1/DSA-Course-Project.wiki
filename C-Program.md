#include<stdio.h> <br>
#include<stdlib.h> <br>

struct category <br>
{<br>
    char name;<br>
    struct product;<br>
}<br>

struct product<br>
{<br>
    char name[15];<br>
    float cost;<br>
    char color[5];<br>
    int quantity;<br>
    char brand[10];<br>
    char arrivalDate[10];<br>
    float rating;<br>
    char size[5];<br>
}<br>

struct discount<br>
{<br>
    char name[15];<br>
    float percent;<br>
}<br>