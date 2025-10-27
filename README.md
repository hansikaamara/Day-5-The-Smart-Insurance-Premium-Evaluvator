#include <stdio.h>

int main() {
    int age, health;
    char gender;
    float premium;

    printf("Enter age: ");
    scanf("%d", &age);
    
    printf("Enter gender (M/F): ");
    scanf(" %c", &gender);
    
    printf("Health condition (1-Healthy / 0-Unhealthy): ");
    scanf("%d", &health);
    
    printf("Customer Details :\n");
    
    printf("Age : %d\n",age);
    
    printf("Gender : %c\n",gender);
    
    
    if (health == 0 && age > 60) {
        printf("Not Eligible for Insurance.\n");
        return 0;
    }
    
    if (age < 25) {
        if (health == 1) premium = 5000;
        else premium = 0; 
    } else if (age <= 40) {
        if (health == 1) premium = 7000;
        else premium = 9500;
    } else if (age <= 60) {
        if (health == 1) premium = 10000;
        else premium = 13000;
    } else {
        if (health == 1) premium = 15000;
        else premium = 0; 
    }
    if ((gender == 'F' || gender == 'f') && premium > 0) {
        premium = premium * 0.9;
    }
    
    if (premium > 0) {
        printf("Final Premium: %f\n", premium);
    } else {
        printf("Not Eligible for Insurance.\n");
    }
    
    return 0;
}
