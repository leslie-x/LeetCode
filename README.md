# Algorithms Collection

This repository contains implementations of various searching and sorting algorithms in Python.

## Table of Contents
- [Search Algorithms](#search-algorithms)
- [Sort Algorithms](#sort-algorithms)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

## Search Algorithms

The `Search` directory contains implementations of different search algorithms:

- **Binary Search** (`binarySearch.py`): An efficient algorithm for finding an item in a sorted list
- **Block Search** (`blockSearch.py`): A search algorithm that divides the list into blocks
- **Sequential Search** (`sequentialSearch.py`): A simple search algorithm that checks each element in sequence
- **Quick Sort** (`quickSort.py`): A sorting algorithm (placed in Search directory)
- **Random List** (`randomList.py`): Utility for generating random lists

## Sort Algorithms

The `Sort` directory contains implementations of different sorting algorithms:

- **Bubble Sort** (`bubbleSort.py`): A simple comparison-based sorting algorithm
- **Counting Sort** (`countingSort.py`): A non-comparison-based sorting algorithm
- **Insertion Sort** (`insertionSort.py`): A simple sorting algorithm that builds the final sorted array one item at a time
- **Merge Sort** (`mergeSort.py`): A divide-and-conquer algorithm that divides the input array into halves
- **Quick Sort** (`quickSort.py`): A highly efficient divide-and-conquer sorting algorithm
- **Selection Sort** (`selectionSort.py`): An in-place comparison sorting algorithm
- **Random List** (`randomList.py`): Utility for generating random lists

## Usage

To use any of the algorithms, navigate to the respective directory and run the Python files:

```bash
# For search algorithms
cd Search/
python binarySearch.py

# For sort algorithms
cd Sort/
python mergeSort.py
```

## Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a pull request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.