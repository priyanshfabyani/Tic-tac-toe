# Tic-tac-toe
import random

def print_board(board):
    """Display the current game board"""
    print("\n")
    for i in range(3):
        print(f" {board[i*3]} | {board[i*3+1]} | {board[i*3+2]} ")
        if i < 2:
            print("-----------")
    print("\n")

def check_winner(board, player):
    """Check if a player has won"""
    wins = [
        [0, 1, 2], [3, 4, 5], [6, 7, 8],  # rows
        [0, 3, 6], [1, 4, 7], [2, 5, 8],  # columns
        [0, 4, 8], [2, 4, 6]              # diagonals
    ]
    for combo in wins:
        if all(board[i] == player for i in combo):
            return True
    return False

def is_board_full(board):
    """Check if the board is full"""
    return all(cell in ['X', 'O'] for cell in board)

def get_available_moves(board):
    """Return list of available positions"""
    return [i for i in range(9) if board[i] not in ['X', 'O']]

def computer_move(board):
    """AI makes a move (medium difficulty)"""
    # Try to win
    for move in get_available_moves(board):
        board[move] = 'O'
        if check_winner(board, 'O'):
            board[move] = str(move + 1)
            return move
        board[move] = str(move + 1)
    
    # Block player from winning
    for move in get_available_moves(board):
        board[move] = 'X'
        if check_winner(board, 'X'):
            board[move] = str(move + 1)
            return move
        board[move] = str(move + 1)
    
    # Take center if available
    if 4 in get_available_moves(board):
        return 4
    
    # Take a corner
    corners = [i for i in [0, 2, 6, 8] if i in get_available_moves(board)]
    if corners:
        return random.choice(corners)
    
    # Take any available space
    return random.choice(get_available_moves(board))

def play_game():
    """Main game loop"""
    board = [str(i+1) for i in range(9)]
    
    print("=" * 40)
    print("  Welcome to Tic Tac Toe!")
    print("=" * 40)
    print("\nYou are X, Computer is O")
    print("Enter a number (1-9) to make your move")
    print_board(board)
    
    while True:
        # Player's turn
        while True:
            try:
                move = int(input("Your move (1-9): ")) - 1
                if move < 0 or move > 8:
                    print("Please enter a number between 1 and 9")
                    continue
                if board[move] in ['X', 'O']:
                    print("That position is already taken!")
                    continue
                break
            except ValueError:
                print("Please enter a valid number")
        
        board[move] = 'X'
        print_board(board)
        
        if check_winner(board, 'X'):
            print("🎉 Congratulations! You won!")
            break
        
        if is_board_full(board):
            print("It's a tie!")
            break
        
        # Computer's turn
        print("Computer is thinking...")
        comp_move = computer_move(board)
        board[comp_move] = 'O'
        print(f"Computer chose position {comp_move + 1}")
        print_board(board)
        
        if check_winner(board, 'O'):
            print("💻 Computer wins! Better luck next time!")
            break
        
        if is_board_full(board):
            print("It's a tie!")
            break
    
    # Ask to play again
    play_again = input("\nPlay again? (y/n): ").lower()
    if play_again == 'y':
        play_game()
    else:
        print("Thanks for playing!")

if __name__ == "__main__":
    play_game()
