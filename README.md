# miniproject
#include <stdio.h>
#include <stdlib.h>

struct Patient {
    char name[50];
    char problem[100];
    char address[100];
    char dischargeDate[20];
    char nextCheckupDate[20];
    float bill;
};

int main() {
    struct Patient *p;

    // Dynamic memory allocation
    p = (struct Patient *)malloc(sizeof(struct Patient));

    if (p == NULL) {
        printf("Memory allocation failed!\n");
        return 1;
    }

    // Input patient details
    printf("Enter Patient Name: ");
    fgets(p->name, 50, stdin);

    printf("Enter Patient Problem: ");
    fgets(p->problem, 100, stdin);

    printf("Enter Patient Address: ");
    fgets(p->address, 100, stdin);

    printf("Enter Approved Discharge Date (DD/MM/YYYY): ");
    fgets(p->dischargeDate, 20, stdin);

    printf("Enter Hospital Fees Bill: ");
    scanf("%f", &p->bill);
    getchar(); // clear buffer

    printf("Enter Next Checkup Date (DD/MM/YYYY): ");
    fgets(p->nextCheckupDate, 20, stdin);

    // Display patient details
    printf("\n-------------------------------\n");
    printf("     PATIENT DETAILS\n");
    printf("-------------------------------\n");
    printf("Name            : %s", p->name);
    printf("Problem         : %s", p->problem);
    printf("Address         : %s", p->address);
    printf("Discharge Date  : %s", p->dischargeDate);
    printf("Fees Bill       : Rs. %.2f\n", p->bill);
    printf("Next Checkup    : %s", p->nextCheckupDate);

    // Notification
    printf("\n-------------------------------\n");
    printf("        NOTIFICATION\n");
    printf("-------------------------------\n");
    printf("Dear %s", p->name);
    printf("You are successfully discharged on %s", p->dischargeDate);
    printf("Your total hospital bill is Rs. %.2f\n", p->bill);
    printf("Please come for next checkup on %s", p->nextCheckupDate);
    printf("Thank you! Take care.\n");

    // Free memory
    free(p);

    return 0;
}
