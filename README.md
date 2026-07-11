# python-guessing-game
A simple number guessing game built with Python.





import random

def play_game():
    print("Welcome to the Number Guessing Game!")
    print("I am thinking of a number between 1 and 50.")
    
    # Generate a random target number
    secret_number = random.randint(1, 50)
    attempts = 0
    
    while True:
        try:
            # Get user guess
            guess = int(input("Enter your guess: "))
            attempts += 1
            
            # Check the guess
            if guess < secret_number:
                print("Too low! Try a higher number.")
            elif guess > secret_number:
                print("Too high! Try a lower number.")
            else:
                print(f"🎉 Correct! You found the number in {attempts} attempts.")
                break
        except ValueError:
            print("❌ Invalid input. Please enter a valid number.")

if __name__ == "__main__":
    play_game()
