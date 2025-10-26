# Project-1
Rock Paper Scissors Game

    
    #include <stdio.h>
    #include <stdlib.h>
    #include <time.h>

    int main()
    {
    int Userchoice, Computerchoice;
    char playagain;
    printf("--- Rock Paper Scissors Game ---\n");

    srand(time(0));

    do
    {
        printf("Enter your choice:\n");
        printf(" 1. Rock\n 2. Paper\n 3. Scissors\n");
        printf("Your choice: ");
        scanf("%d", &Userchoice);

        Computerchoice = (rand() % 3) + 1;

        if (Computerchoice == 1)
        {
            printf("Computer chose: Rock\n");
        }
        else if (Computerchoice == 2)
        {
            printf("Computer chose: Paper\n");
        }
        else
        {
            printf("Computer chose: Scissors\n");
        }

        if (Userchoice == Computerchoice)
        {
            printf("It's a draw!\n");
        }
        else if ((Userchoice == 1 && Computerchoice == 3) ||
                 (Userchoice == 2 && Computerchoice == 1) ||
                 (Userchoice == 3 && Computerchoice == 2))
        {
            printf("You win!\n");
        }
        else
        {
            printf("You lose!\n");
        }

        printf("Do you want to play again: \n ");
        scanf(" %c", &playagain);
    } while (playagain == 'y' || playagain == 'Y');

    printf("Thanks for playing \n");

    return 0;
}
