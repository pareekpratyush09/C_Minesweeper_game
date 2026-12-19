/*
 * Basic Minesweeper - one fixed board per difficulty.
 *
 * Build:  gcc -Wall -Wextra -std=c99 -o minesweeper_basic minesweeper_basic.c
 * Run:    ./minesweeper_basic
 *
 * Enter a cell as  row,col  (e.g. 1,2). Rows/columns start at 0.
 * Opening a cell with 0 neighbouring mines automatically opens its
 * neighbours too (same idea as Google Minesweeper).
 */

#include <stdio.h>
#include <ctype.h>

#define MAX 12   /* biggest board (hard) is 12 x 12 */

typedef enum { PLAYING, WON, LOST } GameStatus;

/* -1 = mine. The other numbers are recomputed in fix_counts(),
   so only the positions of the -1s matter. */
static const int easy[6][6] = {
    { -1, -1,  1,  0,  0,  0 },
    {  3, -1,  2,  0,  0,  0 },
    {  1,  1,  1,  1,  1,  1 },
    {  0,  0,  0,  1, -1,  1 },
    {  0,  0,  0,  1,  2,  2 },
    {  0,  0,  0,  0,  1, -1 }
};

static const int medium[9][9] = {
    {  1, -1,  2,  2, -1,  1,  1,  1,  1 },
    {  3,  3, -1,  2,  1,  2,  2, -1,  1 },
    { -1,  2,  1,  2,  2, -1,  2,  2,  2 },
    {  2,  2,  2, -1,  3,  2,  1,  1, -1 },
    {  2, -1,  3,  2, -1,  2,  1,  2,  1 },
    {  1,  1,  4,  3,  2,  2, -1,  1,  1 },
    {  1,  2, -1,  1,  2,  2,  2,  1,  0 },
    { -1,  2,  1,  2,  1, -1,  2,  2,  1 },
    {  1,  1,  0,  1,  1,  1,  2, -1,  1 }
};

static const int hard[12][12] = {
    {  1,  2, -1,  1,  0,  1,  2, -1,  2,  1,  1,  0 },
    {  2, -1,  2,  2,  1,  1,  2,  2,  3, -1,  2,  1 },
    {  2,  2,  2,  2, -1,  1,  2,  3,  3,  2,  3, -1 },
    { -1,  2,  1,  2,  1,  2, -1,  3, -1,  2,  2,  1 },
    {  1,  2, -1,  1,  1,  3,  3,  4,  2,  2, -1,  1 },
    {  0,  1,  1,  1,  2, -1, -1,  3,  2,  3,  2,  1 },
    {  1, -1,  2,  1,  2,  3,  3,  2,  2, -1,  2,  1 },
    {  2,  2,  2, -1,  2,  2,  2,  2,  3,  2,  3, -1 },
    { -1,  2,  2,  2,  2,  2, -1,  2,  2,  2,  2,  1 },
    {  1,  2,  2,  2, -1,  3,  2,  3, -1,  3,  2,  1 },
    {  0,  1, -1,  2,  2,  3,  1,  2,  2,  3, -1,  1 },
    {  0,  1,  1,  1,  2, -1,  1,  0,  2, -1,  2,  1 }
};

/* Game state (one game at a time) */
static int grid[MAX][MAX];    /* -1 = mine, 0..8 = adjacent mines */
static int shown[MAX][MAX];   /* 1 = opened */
static int rows, cols;
static int mines, openedSafe; /* mines on board, safe cells opened so far */

static const char *status_name(GameStatus s) {
    if (s == WON)  return "WON";
    if (s == LOST) return "LOST";
    return "PLAYING";
}

/* Copy a chosen layout into grid[][] */
static void load_board(const int *src, int r, int c) {
    rows = r;
    cols = c;
    mines = 0;
    openedSafe = 0;
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++) {
            grid[i][j]  = src[i * cols + j];
            shown[i][j] = 0;
            if (grid[i][j] == -1) mines++;
        }
}

/* Recompute every number from the mine positions */
static void fix_counts(void) {
    for (int i = 0; i < rows; i++)
        for (int j = 0; j < cols; j++) {
            if (grid[i][j] == -1) continue;
            int n = 0;
            for (int di = -1; di <= 1; di++)
                for (int dj = -1; dj <= 1; dj++) {
                    int ni = i + di, nj = j + dj;
                    if ((di || dj) && ni >= 0 && ni < rows && nj >= 0 && nj < cols
                        && grid[ni][nj] == -1)
                        n++;
                }
            grid[i][j] = n;
        }
}

/* Open a safe cell. If it has 0 adjacent mines, open all 8 neighbours too
   (and keep going from any neighbour that is also 0). */
static void open_cell(int r, int c) {
    if (r < 0 || r >= rows || c < 0 || c >= cols) return;
    if (shown[r][c]) return;

    shown[r][c] = 1;
    openedSafe++;

    if (grid[r][c] == 0)
        for (int dr = -1; dr <= 1; dr++)
            for (int dc = -1; dc <= 1; dc++)
                if (dr || dc) open_cell(r + dr, c + dc);
}

static void print_board(GameStatus status) {
    printf("\n    ");
    for (int j = 0; j < cols; j++) printf("%2d ", j);
    printf("\n");

    for (int i = 0; i < rows; i++) {
        printf("%2d  ", i);
        for (int j = 0; j < cols; j++) {
            char ch;
            if (shown[i][j])
                ch = grid[i][j] == 0 ? '.' : (char)('0' + grid[i][j]);
            else if (status != PLAYING && grid[i][j] == -1)
                ch = '*';          /* game over: show the mines */
            else
                ch = '#';
            printf(" %c ", ch);
        }
        printf("\n");
    }
}

static void flush_line(void) {
    int ch;
    while ((ch = getchar()) != '\n' && ch != EOF) { }
}

int main(void) {
    char diff = 0;

    /* ---- choose difficulty ---- */
    while (1) {
        printf("Enter Game Difficulty (E, M, H): ");
        if (scanf(" %c", &diff) != 1) return 1;   /* input closed */
        flush_line();
        diff = (char)toupper((unsigned char)diff);

        if (diff == 'E') {
            printf("Preparing Easy GameMode:\n");
            load_board(&easy[0][0], 6, 6);
            break;
        } else if (diff == 'M') {
            printf("Preparing Medium GameMode:\n");
            load_board(&medium[0][0], 9, 9);
            break;
        } else if (diff == 'H') {
            printf("Preparing Hard GameMode:\n");
            load_board(&hard[0][0], 12, 12);
            break;
        }
        printf("Please input a valid difficulty.\n");
    }
    fix_counts();

    printf("Enter a cell as row,col (e.g. 1,2). Counting starts at 0.\n");

    GameStatus status = PLAYING;
    print_board(status);
    printf("Status: %s\n", status_name(status));

    /* ---- main loop ---- */
    while (status == PLAYING) {
        int r, c;
        printf("\nEnter row,col: ");

        int got = scanf("%d%*[ ,]%d", &r, &c);
        if (got == EOF) break;              /* input closed */
        if (got != 2) {
            flush_line();
            printf("Invalid input. Use the form 1,2\n");
            printf("Status: %s\n", status_name(status));
            continue;
        }
        flush_line();

        if (r < 0 || r >= rows || c < 0 || c >= cols) {
            printf("(%d,%d) is outside the %dx%d board.\n", r, c, rows, cols);
        } else if (shown[r][c]) {
            printf("(%d,%d) is already open.\n", r, c);
        } else if (grid[r][c] == -1) {
            printf("(%d,%d) is a MINE! BOOM.\n", r, c);
            status = LOST;
        } else {
            int before = openedSafe;
            open_cell(r, c);
            printf("(%d,%d) is safe with %d adjacent mine(s). Opened %d cell(s).\n",
                   r, c, grid[r][c], openedSafe - before);
            if (openedSafe == rows * cols - mines) status = WON;
        }

        print_board(status);
        printf("Status: %s\n", status_name(status));
    }

    if (status == WON)  printf("\nYou cleared the board. You win!\n");
    if (status == LOST) printf("\nGame over. Better luck next time.\n");
    return 0;
}