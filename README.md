
board = ["1", "2", "3",
         "4", "5", "6",
         "7", "8", "9"]


def print_board(board):
    print()
    print(f"{board[0]} | {board[1]} | {board[2]}")
    print("--+---+--")
    print(f"{board[3]} | {board[4]} | {board[5]}")
    print("--+---+--")
    print(f"{board[6]} | {board[7]} | {board[8]}")
    print()

# Function to check winner
def check_winner(player):
    win_combos = [
        [0,1,2], [3,4,5], [6,7,8],  
        [0,3,6], [1,4,7], [2,5,8],  
        [0,4,8], [2,4,6]            
    ]
    for combo in win_combos:
        if board[combo[0]] == board[combo[1]] == board[combo[2]] == player:
            return True
    return False

# Game loop
current_player = "X"
moves = 0

while moves < 9:
    print_board(board)
    move = input(f"Player {current_player}, choose a position (1-9): ")

    if move not in board:
        print("Invalid or taken spot. Try again.")
        continue

    # Replace number with player symbol
    index = board.index(move)
    board[index] = current_player
    moves += 1

    if check_winner(current_player):
        print_board(board)
        print(f"🎉 Player {current_player} wins!")
        break

    # Switch player
    current_player = "O" if current_player == "X" else "X"

else:
    print_board(board)
    print("It's a draw! 🤝")
