<div align="left">

### 42_cursus_push_swap![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)

<nav>

### Summary![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#common-instructions">Common Instructions</a></li>
    <li><a href="#mandatory-part">Mandatory Part</a></li>
    <li><a href="#code-overview">Code Overview</a></li>
    <li><a href="#render">Render</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
</ul>
</nav>

<div align="left">

### Introduction![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="introduction">

<div align="justify">

The <code>push_swap</code> project is designed to test and improve your algorithmic skills by sorting data using stacks. You will implement a program that sorts a stack of integers using a defined set of operations. The goal is to achieve this with the minimum number of operations.

</div>
</section>
</div>

<div align="left">

### Common Instructions![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="common-instructions">

<ul>
    <li>The project must be written in C and conform to the coding norm.</li>
    <li>Functions must handle errors gracefully without causing unexpected termination (e.g., segmentation faults).</li>
    <li>All allocated memory must be properly freed to avoid leaks.</li>
    <li>A Makefile must be provided to compile the project with the necessary flags: -Wall, -Wextra, and -Werror.</li>
    <li>The Makefile should include at least the rules: <code>$(NAME)</code>, <code>all</code>, <code>clean</code>, <code>fclean</code>, and <code>re</code>.</li>
</ul>
</section>
</div>

<div align="left">

### Mandatory Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="mandatory-part">

<h3>Rules</h3>
<p>The <code>push_swap</code> program must sort a list of integers passed as arguments using two stacks named <code>a</code> and <code>b</code>. Initially, stack <code>a</code> contains the integers, and stack <code>b</code> is empty. The program must produce the shortest sequence of operations to sort the integers in ascending order in stack <code>a</code>.</p>
<p>The allowed operations are:</p>
<ul>
    <li><code>sa</code>: Swap the first two elements at the top of stack <code>a</code>.</li>
    <li><code>sb</code>: Swap the first two elements at the top of stack <code>b</code>.</li>
    <li><code>ss</code>: <code>sa</code> and <code>sb</code> simultaneously.</li>
    <li><code>pa</code>: Push the top element of stack <code>b</code> onto stack <code>a</code>.</li>
    <li><code>pb</code>: Push the top element of stack <code>a</code> onto stack <code>b</code>.</li>
    <li><code>ra</code>: Rotate stack <code>a</code> upwards (top element becomes the last).</li>
    <li><code>rb</code>: Rotate stack <code>b</code> upwards (top element becomes the last).</li>
    <li><code>rr</code>: <code>ra</code> and <code>rb</code> simultaneously.</li>
    <li><code>rra</code>: Reverse rotate stack <code>a</code> (bottom element becomes the first).</li>
    <li><code>rrb</code>: Reverse rotate stack <code>b</code> (bottom element becomes the first).</li>
    <li><code>rrr</code>: <code>rra</code> and <code>rrb</code> simultaneously.</li>
</ul>

<h3>Output</h3>
<ul>
    <li>The operations are printed on the standard output, one per line.</li>
    <li>If no argument is given, the program displays nothing and returns.</li>
    <li>Invalid input (an argument that is not an integer, a value outside the <code>int</code> range, a duplicate) is reported on the standard error.</li>
    <li>The evaluation counts the operations: the fewer instructions for 100 and 500 random numbers, the better the grade.</li>
</ul>
</section>
</div>

<div align="left">

### Code Overview![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="code-overview">

<h3>Sorting strategy</h3>
<p>The program reads its numbers either as separate arguments or as a single quoted string, then picks a strategy from the size of stack <code>a</code>:</p>
<ul>
    <li><strong>2 or 3 numbers:</strong> a direct case analysis on the position of the biggest value, with at most one rotation and one swap.</li>
    <li><strong>5 numbers:</strong> the two smallest values are pushed to <code>b</code> (rotating <code>a</code> from the shorter side), the remaining three are sorted, then <code>b</code> is pushed back.</li>
    <li><strong>Any other size:</strong> every value is first replaced by its rank (index 1 to n). Stack <code>a</code> is then cut into partitions of ranks: 3 partitions up to 50 numbers, plus one for every extra 50 numbers. Each partition is pushed to <code>b</code>, rotating <code>a</code> with <code>ra</code> or <code>rra</code> depending on which candidate is closer to the top or to the bottom. Finally, the highest remaining rank is brought to the top of <code>b</code> with <code>rb</code> or <code>rrb</code> and pushed back to <code>a</code>, until <code>b</code> is empty.</li>
</ul>

<h3>Files</h3>
<ul>
    <li><code>push_swap_main.c</code>: The main entry point of the program, which initializes the stacks, processes input, and invokes the sorting algorithm.</li>
    <li><code>push_swap_split.c</code>: Splits a single quoted argument into separate numbers.</li>
    <li><code>push_swap_utils.c</code>: Shared helpers: list size, last node, <code>atoi</code> with overflow detection, number check, smallest node.</li>
    <li><code>error_check.c</code>: Detects duplicates in the input.</li>
    <li><code>pile_memory_management.c</code>: Manages the memory allocation and deallocation for the stacks (doubly linked lists).</li>
    <li><code>pile_operations.c</code>: Contains the low-level list manipulations behind the operations: swap, rotate, reverse rotate, and the transfer of a node from one stack to the other.</li>
    <li><code>pile_swapper.c</code> and <code>pile_swapper_2.c</code>: The operations applied to a single stack (<code>sa</code>, <code>sb</code>, <code>ra</code>, <code>rb</code>, <code>rra</code>, <code>rrb</code>), each printing its name.</li>
    <li><code>pile_interchanger.c</code>: The operations that involve both stacks (<code>ss</code>, <code>pa</code>, <code>pb</code>, <code>rr</code>, <code>rrr</code>).</li>
    <li><code>tiny_sort.c</code>: Provides optimized sorting methods for small sets of integers (2, 3 and 5 numbers).</li>
    <li><code>sort_index.c</code>: Assigns each value its rank and finds the closest values of the current partition, from the top and from the bottom of the stack.</li>
    <li><code>sort_group.c</code>: Computes the number of partitions, pushes them to <code>b</code> and brings them back to <code>a</code>.</li>
    <li><code>sort_rotation.c</code>: Chooses between rotating and reverse rotating to minimize the number of operations.</li>
    <li><code>sort_pile.c</code>: Numbers the position of each node in a stack.</li>
</ul>

<h3>Compilation</h3>
<p>The provided Makefile has the rules <code>all</code>, <code>clean</code>, <code>fclean</code>, <code>re</code> and <code>debug</code>. In its current state, its <code>$(NAME)</code> rule packs the object files with <code>ar</code>, so the resulting <code>push_swap</code> file is an archive rather than an executable. The program can be built directly with the same flags:</p>

```sh
cc -Wall -Wextra -Werror -I Includes Src/*.c -o push_swap
./push_swap 3 1 5 2 4
./push_swap "3 1 5 2 4"
```

</section>
</div>

<div align="left">

### Render![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="render">

<p>Output of the program for five numbers: the two smallest values go to <code>b</code>, the three others are sorted, then <code>b</code> comes back.</p>

<div align="center">

<img src="https://raw.githubusercontent.com/FlorentBelotti/42_cursus_push_swap/8ed65d978e5c66d464ea6014c1904ef9a9454c27/assets/push_swap_output.png" alt="Terminal output of ./push_swap 3 1 5 2 4: ra, pb, ra, pb, sa, pa, pa" width="60%">

</div>
</section>
</div>

<div align="left">

### Conclusion![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="conclusion">

<div align="justify">

<p>push_swap is about choosing an algorithm under a constraint: only two stacks and eleven operations, with the number of printed instructions as the measure of success. This implementation handles the very small inputs case by case and the larger ones by ranking the values and moving them between the stacks in partitions, always choosing the shorter rotation. Working on it meant manipulating doubly linked lists, validating user input and thinking about the cost of every single move.</p>

</div>
</section>
</div>

</div>
