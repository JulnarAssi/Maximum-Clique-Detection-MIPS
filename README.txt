Maximum Clique Detection in a Graph Using MIPS Assembly

A MIPS assembly-based system that reads graph data from text files, detects the maximum clique using a brute-force approach, and writes the results to an output file.

---

## Features

>> Read graph adjacency matrix from input text files  
>> Detect the maximum clique in the graph  
>> Brute-force subset checking approach  
>> Output results to text files  
>> Error handling for invalid files and invalid graph data  
>> Support for graphs up to 5 vertices  

---

## System Design

>> File Reader Module     → Reads adjacency matrix input  
>> Clique Detection Logic → Checks valid clique subsets  
>> Output Module          → Writes results to output file  

---

## Technologies Used

> MIPS Assembly  
> MARS / QtSPIM  
> File Handling  
> Graph Representation using Adjacency Matrix  

---

## Project Structure


maximum-clique-detection-mips
│
├── src
├── input
├── output
└── README.md


---

## How to Run

1. Open the project using MARS or QtSPIM

2. Prepare the input graph text file

3. Run the assembly program

4. Check the generated output file for results

---

## Input

> Graph adjacency matrix stored in a text file

Example:


0 1 1 1 0
1 0 1 1 1
1 1 0 1 0
1 1 1 0 1
0 1 0 1 0


---

## Output

Maximum clique size: 4
Vertices in maximum clique: 0 1 2 3 


---

## What I Learned

> Low-level algorithm implementation  
> Register and memory management in MIPS  
> File input/output in assembly language  
> Graph processing using adjacency matrices  
> Brute-force problem solving techniques  

---

## Author

	> Julnar Nall Assi

	> Doua Odeh

---

## Notes

This project demonstrates skills in:

> Assembly programming  
> Graph algorithms  
> Low-level debugging  
> Problem solving and algorithm implementation  

---

## Future Improvements

> Support larger graph sizes  
> Improve algorithm efficiency  
> Add optimized clique detection techniques  
> Improve input validation  