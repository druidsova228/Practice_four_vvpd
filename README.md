# Fourth practical work on VVPD

A console program in Python that creates a two-dimensional integer array and performs basic operations on it using `numpy`.

## Run

Python 3.8+ and the `numpy` package are required:

```bash
pip install numpy
python main.py
```

## Functions

### `creating_array()`
Asks for the number of rows and columns, then offers two ways to fill the matrix: manually (each element is entered with its position shown) or automatically (`np.random.randint(0, 101, ...)`, random numbers from 0 to 100). Returns a `numpy.ndarray`, or an empty array when the user goes back to the main menu.

### `func_a(arr)`
Computes the sum of each row (`axis=1`) and each column (`axis=0`) with `np.sum` and prints both sets of sums.

### `func_b(arr)`
Prints the main diagonal via `arr.diagonal()` and the secondary diagonal via `arr.T[::-1].diagonal()`.

### `func_c(arr)`
Takes the upper triangular part of the matrix without the main diagonal (`np.triu(arr, 1)`), flattens it and counts how many elements are strictly positive.

### `func_d(arr)`
Calculates the mean of each row (`np.mean(arr, axis=1)`), finds the row(s) with the maximum mean using `np.where` and prints their indices together with the value.

### `func_e(arr)`
For every row that contains no zeros, prints the sum of its positive elements. If every row contains a zero, prints a corresponding message.

### `main loop`
Runs the interactive console menu: create a new array, show the current array, open the submenu with operations `a`–`e`, or quit the program. Invalid input is caught with `try/except` and does not terminate the program.

## License

This project is distributed under the MIT License — see the [LICENSE](LICENSE) file for details.
