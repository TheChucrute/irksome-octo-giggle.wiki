#include<stdio.h>
#include<time.h>

int main()
{
char mes[4], dia[3], ano[5];
strcpy(mes, "");
strcpy(dia, "");
strcpy(ano, "");
strncat(mes, __DATE__ , 3);
strncat(dia, __DATE__ +4, 2);
strncat(ano, __DATE__ +7, 4);
printf("%s %s %s\n", dia, mes, ano);
system("PAUSE");
}
