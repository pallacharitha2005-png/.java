import java.util.Random;
import java.util.Scanner;

public class NumberGuessingGame {

    // Method to play one round
    public static int playGame(Scanner sc) {
        Random random = new Random();
        int number = random.nextInt(100) + 1; // 1 to 100
        int maxAttempts = 7;
        int attempts = 0;

        System.out.println("\nI have selected a number between 1 and 100.");
        System.out.println("You have " + maxAttempts + " attempts to guess it.");

        while (attempts < maxAttempts) {
            System.out.print("Enter your guess: ");
            int guess = sc.nextInt();
            attempts++;

            if (guess == number) {
                System.out.println("🎉 Correct! You guessed the number in " + attempts + " attempts.");
                return maxAttempts - attempts + 1; // score
            } 
            else if (guess < number) {
                System.out.println("Too low!");
            } 
            else {
                System.out.println("Too high!");
            }

            System.out.println("Attempts left: " + (maxAttempts - attempts));
        }

        System.out.println("❌ You ran out of attempts. The number was " + number + ".");
        return 0; // no score
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int totalScore = 0;

        while (true) {
            totalScore += playGame(sc);

            System.out.print("\nDo you want to play again? (y/n): ");
            char choice = sc.next().toLowerCase().charAt(0);

            if (choice != 'y') {
                break;
            }
        }

        System.out.println("\n🏆 Game Over!");
        System.out.println("Your total score is: " + totalScore);

        sc.close();
    }
}
