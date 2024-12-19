This section describes how AI decides his best move and evaluate his performance using different heuristic algorithms, implementation details along with their corresponding pseudo code. 

## The Role of Alpha-Beta Pruning with Minimax

During the first phase, AI optimizes its decision making process by recursively simulates all possible move till depth 5, evaluating each move and selecting the best one based on a heuristic evaluation function. Alpha-Beta pruning enhances the efficiency of this algorithm by pruning branches that cannot possibly influence the final decision.

### Pseudocode:  
```python
function MinimaxAlphaBeta (board, depth, maximizingPlayer, alpha, beta, player, phase, parentBoard, millFound, redPlaced, whitePlaced):

Base case: If at maximum depth, game is over, or first phase ends
    if depth is 0 or game_over(board) or first_phase_end(redPlaced, whitePlaced):
        Evaluate and return board score    
    // If a mill has been found, handle capturing moves
    if millFound:
        if maximizingPlayer:
            maxEval = -∞
            for each possible kill move:
                save current board as parentBoard
                newBoard = make_kill(board, selected move)
                Reset millFound after the kill
                eval = Call (MinimaxAlphaBeta) with depth--
                maxEval = max (maxEval, eval)
                alpha = max (alpha, eval)
                if beta <= alpha:
                    break // Beta cutoff
            return maxEval

        else:
            minEval = ∞
            for each possible kill move:
                save current board as parentBoard
                newBoard = make_kill(board, selected move)
                Reset millFound after the kill
                eval = Call (MinimaxAlphaBeta) with depth--
                minEval = min (minEval, eval)
                beta = min (beta, eval)
                if beta <= alpha:
                    break // Alpha cutoff
            return minEval
    
    // If no mill is found, proceed with normal moves
    else:
        if maximizingPlayer:
            maxEval = -∞
            for each possible move:
                save current board as parentBoard
                newBoard = make_move(board, selected move, player)
                Increment red pieces placed
                if check_mill(newBoard, selected move, player):
                    millFound = True
                    eval = Call (MinimaxAlphaBeta) with same depth
                else:
                    millFound = False
                    eval = Call (MinimaxAlphaBeta) with depth--
                maxEval = max (maxEval, eval)
                alpha = max (alpha, eval)
                if beta <= alpha:
                    break // Beta cutoff
            return maxEval


        else:
            minEval = ∞
            for each possible move:
                save current board as parentBoard
                newBoard = make_move(board, selected move, opponent(player))
                // Increment white pieces placed
                if check_mill(newBoard, selected move, opponent(player)):
                    millFound = True
                    eval = Call (MinimaxAlphaBeta) with same depth
                else:
                    millFound = False
                    eval = Call (MinimaxAlphaBeta) with same depth--
                minEval = min(minEval, eval)
                beta = min(beta, eval)
                if beta <= alpha:
                    break // Alpha cutoff
            return 
```

## The Role of Genetic Algorithm 

In the second phase of the game, the AI optimizes its decision-making process using a Genetic Algorithm (GA). The GA generates a population of possible moves, which are then evaluated based on a heuristic function. Through processes like selection, crossover, and mutation, the GA iteratively refines these moves, seeking the most effective strategy. This approach allows the AI to explore a wide range of potential moves and evolve better strategies over generations. By focusing on the most promising options, the GA efficiently guides the AI towards the best possible decisions in the game’s complex mid-phase.

### Pseudocode:  
```python
def genetic_algorithm(board, current_player, depths):
    # Initialize parameters
    POPULATION_SIZE = 10
    GENE_SIZE = 10
    GENERATIONS = 10
    MUTATION_RATE = 0.1

    # Initialize memory to store move evaluations
    Memory = {}

    # Define helper functions
    def crossover(parent1, parent2):
        # Create two new children by combining genes from the parents
        child1, child2 = combine_genes(parent1, parent2)
        return child1, child2

    def mutate(chromosome):
        # Randomly alter a gene in the chromosome based on mutation rate
        if should_mutate(MUTATION_RATE):
            change_random_gene(chromosome)

    def random_move():
        # Generate a random legal move for the current player
        return pick_random_legal_move()

    def most_frequent_tuple(moves):
        # Find and return the move that appears most frequently in the list
        return find_most_common_move(moves)

    def all_legal_moves():
        # Get all possible legal moves for the current player
        return generate_all_legal_moves()

    def find_score_of_legal_moves(moves):
        # Evaluate each move and store the score in Memory
        for move in moves:
            score = evaluate_move(move)
            Memory[move] = score

    # Generate all legal moves and evaluate them
    legal_moves = all_legal_moves()
    find_score_of_legal_moves(legal_moves)

    # Initialize population with random chromosomes
    population = generate_random_population(POPULATION_SIZE)

    # Run the genetic algorithm for a set number of generations
    for generation in range(GENERATIONS):
        new_population = []

        # Calculate fitness for each chromosome
        fitness_scores = [chromosome.fitness() for chromosome in population]

        # Generate a new population
        while len(new_population) < POPULATION_SIZE:
            # Select two parents based on fitness
            parent1, parent2 = select_parents(population, fitness_scores)

            # Create children through crossover
            child1, child2 = crossover(parent1, parent2)

            # Apply mutation to the children
            mutate(child1)
            mutate(child2)

            # Add children to the new population
            new_population.extend([child1, child2])

        # Replace old population with the new one
        population = new_population

    # Select the best chromosome based on fitness
    best_chromosome = find_best_chromosome(population)

    # Return the move that appears most frequently in the best chromosome
    return most_frequent_tuple(best_chromosome.moves)
```


## The Role of Fuzzy Logic

During the second phase, the AI assesses the player's performance using a fuzzy logic-based system. It evaluates the timing of moves, the total number of moves made, and the pieces on the board. This system assigns membership values to these factors, and based on the fuzzy logic rules, it calculates a performance score for the player, determining whether the player's actions were excellent, good, moderate, bad, or worst.

### Pseudocode:
```python
Function seconds_membership(crisp_second):
    Initialize degree as an empty dictionary with keys: 'very_early', 'early', 'ok', 'late', 'very_late' and set all to 0

    If 0 <= crisp_second < 15:
        degree['very_early'] = 1
    Else If 15 <= crisp_second < 20:
        degree['very_early'] = Decrease from 1 as crisp_second increases
        degree['early'] = Increase from 0 as crisp_second increases
    Else If 20 <= crisp_second < 25:
        degree['early'] = Increase to 1 as crisp_second increases
    Else If 25 <= crisp_second < 27:
        degree['early'] = Decrease from 1 as crisp_second increases
    Else If 27 <= crisp_second < 30:
        degree['early'] = Decrease from 1 as crisp_second increases
        degree['ok'] = Increase from 0 as crisp_second increases
    Else If 30 <= crisp_second < 34:
        degree['ok'] = Increase to 1 as crisp_second increases
    Else If 34 <= crisp_second < 40:
        degree['ok'] = Decrease from 1 as crisp_second increases
        degree['late'] = Increase from 0 as crisp_second increases
    Else If 40 <= crisp_second < 45:
        degree['late'] = Increase to 1 as crisp_second increases
    Else If 45 <= crisp_second < 55:
        degree['late'] = 1
    Else If 55 <= crisp_second < 65:
        degree['late'] = Decrease from 1 as crisp_second increases
        degree['very_late'] = Increase from 0 as crisp_second increases
    Else If crisp_second >= 65:
        degree['very_late'] = 1
    
    Return degree

# Function to get membership values for total number of moves
Function total_number_move_membership(n):
    Initialize degree as an empty dictionary with keys: 'low', 'avg', 'huge' and set all to 0

    If 0 <= n < 7:
        degree['low'] = 1
    Else If 7 <= n < 10:
        degree['low'] = Decrease from 1 as n increases
        degree['avg'] = Increase from 0 as n increases
    Else If 10 <= n < 11:
        degree['avg'] = 1
    Else If 11 <= n < 12:
        degree['avg'] = Decrease from 1 as n increases
        degree['huge'] = Increase from 0 as n increases
    Else If 12 <= n < 13:
        degree['huge'] = Increase to 1 as n increases
    Else If n >= 13:
        degree['huge'] = 1

    Return degree

# Function to get membership values for number of pieces on the board
Function guti_membership(n):
    Initialize degree as an empty dictionary with keys: 'poor', 'good', 'best' and set all to 0

    If 0 <= n < 3:
        degree['poor'] = 1
    Else If 3 <= n < 5:
        degree['poor'] = Decrease from 1 as n increases
        degree['good'] = Increase from 0 as n increases
    Else If 5 <= n < 7:
        degree['good'] = Decrease from 1 as n increases
        degree['best'] = Increase from 0 as n increases
    Else If n >= 7:
        degree['best'] = 1

    Return degree

# Function to evaluate the rating of the black player
Function evaluate_black_player_rating(sec_degree, M_degree, W_degree, B_degree):
    Initialize rating as an empty dictionary with keys: 'worst', 'bad', 'moderate', 'good', 'excellent' and set all to 0

    rating['excellent'] = Compute maximum of specific fuzzy logic rules
    rating['good'] = Compute maximum of specific fuzzy logic rules
    rating['moderate'] = Compute maximum of specific fuzzy logic rules
    rating['bad'] = Compute maximum of specific fuzzy logic rules
    rating['worst'] = Compute maximum of specific fuzzy logic rules

    Return rating

# Function to find the fuzzy score based on time
Function find_fuzzy_score(time):
    Convert time to seconds since start (crisp_second)
    Get membership degrees for seconds (sec_degree)
    Get membership degrees for total number of moves (M_degree)
    Get membership degrees for white pieces (W_degree)
    Get membership degrees for black pieces (B_degree)
    Compute player ratings using fuzzy logic (ratings_detail)
    Convert ratings to percentage and calculate weighted score (score)
    
    Return score
```