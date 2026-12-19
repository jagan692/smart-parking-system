# smart-parking-system
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

#define TOTAL_SLOTS 10
#define FILE_NAME "parking.dat"

struct Vehicle {
    char number[20];
    char owner[50];
    char type[20];
    int slot;
    time_t entryTime;
    time_t exitTime;
    double fee;
    int active;
};

struct Vehicle *vehicles = NULL;
int count = 0;

// Function declarations
void loadData(void);
void saveData(void);
void addVehicle(void);
void displayVehicles(void);
void showSlots(void);
void searchVehicle(void);
void updateVehicle(void);
void exitVehicle(void);
void deleteRecord(void);
void parkingHistory(void);
int findVehicle(char number[]);
int getAvailableSlot(void);
void displayTime(time_t t);
void readString(char *str, int size);
int readChoice(void);

// Read string safely
void readString(char *str, int size) {
    fgets(str, size, stdin);
    str[strcspn(str, "\n")] = '\0';
}

// Read integer safely
int readChoice(void) {
    char line[50];
    char *end;
    long value;

    readString(line, sizeof(line));
    value = strtol(line, &end, 10);

    if (end == line || *end != '\0')
        return -1;

    return (int)value;
}

// Load saved records
void loadData(void) {
    FILE *fp = fopen(FILE_NAME, "rb");

    if (fp == NULL)
        return;

    struct Vehicle temp;

    while (fread(&temp, sizeof(temp), 1, fp) == 1) {
        struct Vehicle *newList =
            realloc(vehicles, (count + 1) * sizeof(struct Vehicle));

        if (newList == NULL) {
            printf("Memory allocation failed!\n");
            break;
        }

        vehicles = newList;
        vehicles[count++] = temp;
    }

    fclose(fp);
}

// Save records to file
void saveData(void) {
    FILE *fp = fopen(FILE_NAME, "wb");

    if (fp == NULL) {
        printf("Unable to save data!\n");
        return;
    }

    fwrite(vehicles, sizeof(struct Vehicle), count, fp);
    fclose(fp);
}

// Find active vehicle
int findVehicle(char number[]) {
    for (int i = 0; i < count; i++) {
        if (vehicles[i].active &&
            strcmp(vehicles[i].number, number) == 0)
            return i;
    }

    return -1;
}

// Find available parking slot
int getAvailableSlot(void) {
    for (int slot = 1; slot <= TOTAL_SLOTS; slot++) {
        int occupied = 0;

        for (int i = 0; i < count; i++) {
            if (vehicles[i].active && vehicles[i].slot == slot) {
                occupied = 1;
                break;
            }
        }

        if (!occupied)
            return slot;
    }

    return -1;
}

// Display date and time
void displayTime(time_t t) {
    char buffer[30];
    struct tm *timeInfo = localtime(&t);

    if (timeInfo == NULL) {
        printf("Unknown");
        return;
    }

    strftime(buffer, sizeof(buffer), "%d-%m-%Y %H:%M:%S",
             timeInfo);
    printf("%s", buffer);
}

// Add vehicle
void addVehicle(void) {
    struct Vehicle v;

    printf("\n--- VEHICLE ENTRY ---\n");

    printf("Enter Vehicle Number: ");
    readString(v.number, sizeof(v.number));

    if (strlen(v.number) == 0) {
        printf("Invalid vehicle number!\n");
        return;
    }

    if (findVehicle(v.number) != -1) {
        printf("Vehicle already parked!\n");
        return;
    }

    int slot = getAvailableSlot();

    if (slot == -1) {
        printf("Parking is FULL!\n");
        return;
    }

    printf("Enter Owner Name: ");
    readString(v.owner, sizeof(v.owner));

    if (strlen(v.owner) == 0) {
        printf("Invalid owner name!\n");
        return;
    }

    printf("Enter Vehicle Type (Car/Bike): ");
    readString(v.type, sizeof(v.type));

    if (strlen(v.type) == 0) {
        printf("Invalid vehicle type!\n");
        return;
    }

    v.slot = slot;
    v.entryTime = time(NULL);
    v.exitTime = 0;
    v.fee = 0;
    v.active = 1;

    struct Vehicle *newList =
        realloc(vehicles, (count + 1) * sizeof(struct Vehicle));

    if (newList == NULL) {
        printf("Memory allocation failed!\n");
        return;
    }

    vehicles = newList;
    vehicles[count++] = v;

    saveData();

    printf("\nVehicle parked successfully!\n");
    printf("Allocated Parking Slot: %d\n", slot);
}

// Display currently parked vehicles
void displayVehicles(void) {
    printf("\n--- CURRENT PARKING DETAILS ---\n");

    int found = 0;

    for (int i = 0; i < count; i++) {
        if (vehicles[i].active) {
            printf("\nVehicle Number: %s\n", vehicles[i].number);
            printf("Owner Name: %s\n", vehicles[i].owner);
            printf("Vehicle Type: %s\n", vehicles[i].type);
            printf("Parking Slot: %d\n", vehicles[i].slot);
            printf("Entry Time: ");
            displayTime(vehicles[i].entryTime);
            printf("\n");

            found = 1;
        }
    }

    if (!found)
        printf("No vehicles currently parked.\n");
}

// Display parking slot status
void showSlots(void) {
    printf("\n--- PARKING SLOT STATUS ---\n");

    int available = 0;
    int occupied = 0;

    for (int slot = 1; slot <= TOTAL_SLOTS; slot++) {
        int isOccupied = 0;

        for (int i = 0; i < count; i++) {
            if (vehicles[i].active && vehicles[i].slot == slot) {
                isOccupied = 1;
                break;
            }
        }

        if (isOccupied) {
            printf("Slot %02d : OCCUPIED\n", slot);
            occupied++;
        } else {
            printf("Slot %02d : AVAILABLE\n", slot);
            available++;
        }
    }

    printf("\nTotal Slots: %d\n", TOTAL_SLOTS);
    printf("Occupied: %d\n", occupied);
    printf("Available: %d\n", available);
}

// Search vehicle
void searchVehicle(void) {
    char number[20];

    printf("\nEnter Vehicle Number to Search: ");
    readString(number, sizeof(number));

    int index = findVehicle(number);

    if (index == -1) {
        printf("Currently parked vehicle not found!\n");
        return;
    }

    printf("\nVehicle Found!\n");
    printf("Owner: %s\n", vehicles[index].owner);
    printf("Type: %s\n", vehicles[index].type);
    printf("Slot: %d\n", vehicles[index].slot);
}

// Update vehicle details
void updateVehicle(void) {
    char number[20];

    printf("\nEnter Vehicle Number: ");
    readString(number, sizeof(number));

    int index = findVehicle(number);

    if (index == -1) {
        printf("Vehicle not found!\n");
        return;
    }

    printf("Enter New Owner Name: ");
    readString(vehicles[index].owner,
               sizeof(vehicles[index].owner));

    if (strlen(vehicles[index].owner) == 0) {
        printf("Invalid owner name!\n");
        return;
    }

    printf("Enter New Vehicle Type: ");
    readString(vehicles[index].type,
               sizeof(vehicles[index].type));

    if (strlen(vehicles[index].type) == 0) {
        printf("Invalid vehicle type!\n");
        return;
    }

    saveData();
    printf("Vehicle details updated successfully!\n");
}

// Vehicle exit and fee calculation
void exitVehicle(void) {
    char number[20];

    printf("\nEnter Vehicle Number: ");
    readString(number, sizeof(number));

    int index = findVehicle(number);

    if (index == -1) {
        printf("Vehicle not found!\n");
        return;
    }

    vehicles[index].exitTime = time(NULL);

    double seconds =
        difftime(vehicles[index].exitTime,
                 vehicles[index].entryTime);

    int hours = (int)((seconds + 3599) / 3600);

    if (hours < 1)
        hours = 1;

    // Parking fee: Rs.20 per hour
    vehicles[index].fee = hours * 20.0;

    vehicles[index].active = 0;

    printf("\n--- PARKING BILL ---\n");
    printf("Vehicle Number: %s\n", vehicles[index].number);
    printf("Parking Slot: %d\n", vehicles[index].slot);

    printf("Entry Time: ");
    displayTime(vehicles[index].entryTime);

    printf("\nExit Time: ");
    displayTime(vehicles[index].exitTime);

    printf("\nParking Duration: %d hour(s)\n", hours);
    printf("Total Fee: Rs. %.2f\n", vehicles[index].fee);

    saveData();

    printf("Vehicle exit completed successfully!\n");
}

// Delete completed record
void deleteRecord(void) {
    char number[20];

    printf("\nEnter Vehicle Number to Delete: ");
    readString(number, sizeof(number));

    int index = -1;

    for (int i = 0; i < count; i++) {
        if (!vehicles[i].active &&
            strcmp(vehicles[i].number, number) == 0) {
            index = i;
            break;
        }
    }

    if (index == -1) {
        printf("Completed record not found!\n");
        return;
    }

    for (int i = index; i < count - 1; i++) {
        vehicles[i] = vehicles[i + 1];
    }

    count--;

    if (count == 0) {
        free(vehicles);
        vehicles = NULL;
    } else {
        struct Vehicle *newList =
            realloc(vehicles, count * sizeof(struct Vehicle));

        if (newList != NULL)
            vehicles = newList;
    }

    saveData();
    printf("Record deleted successfully!\n");
}

// Display previous parking records
void parkingHistory(void) {
    printf("\n--- PARKING HISTORY ---\n");

    int found = 0;

    for (int i = 0; i < count; i++) {
        if (!vehicles[i].active) {
            printf("\nVehicle Number: %s\n", vehicles[i].number);
            printf("Owner: %s\n", vehicles[i].owner);
            printf("Slot: %d\n", vehicles[i].slot);
            printf("Fee: Rs. %.2f\n", vehicles[i].fee);

            printf("Entry: ");
            displayTime(vehicles[i].entryTime);

            printf("\nExit: ");
            displayTime(vehicles[i].exitTime);
            printf("\n");

            found = 1;
        }
    }

    if (!found)
        printf("No parking history available.\n");
}

// Main function
int main(void) {
    int choice;

    loadData();

    do {
        printf("\n====================================\n");
        printf("   SMART PARKING MANAGEMENT SYSTEM\n");
        printf("====================================\n");

        printf("1. Vehicle Entry\n");
        printf("2. Vehicle Exit\n");
        printf("3. View Parked Vehicles\n");
        printf("4. View Parking Slot Status\n");
        printf("5. Search Vehicle\n");
        printf("6. Update Vehicle Details\n");
        printf("7. Delete Completed Record\n");
        printf("8. Parking History\n");
        printf("9. Exit\n");

        printf("\nEnter Your Choice: ");
        choice = readChoice();

        switch (choice) {
            case 1:
                addVehicle();
                break;

            case 2:
                exitVehicle();
                break;

            case 3:
                displayVehicles();
                break;

            case 4:
                showSlots();
                break;

            case 5:
                searchVehicle();
                break;

            case 6:
                updateVehicle();
                break;

            case 7:
                deleteRecord();
                break;

            case 8:
                parkingHistory();
                break;

            case 9:
                saveData();
                printf("Thank you for using the system!\n");
                break;

            default:
                printf("Invalid choice! Try again.\n");
        }

    } while (choice != 9);

    free(vehicles);

    return 0;
}