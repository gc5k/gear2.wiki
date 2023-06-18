~~~~~~~~~~
gear --propc --bfile Arab295Line --evec 2 --out a
gear --propc --bfile Arab295Line --evec 2 --inbred --out a #if it is inbred population
gear --propc --bfile Arab295Line --evec 2 --max-it 10 --out a
~~~~~~~~~~

Output files

a.vals.txt: eigenvalues (for this example the two values are about 9.35 and 7.70)

a.evecs.txt: snp eigenvectors (first column is snp id)

a.projections.txt: individual-level eigenvector (population structure plot; first two columns are family id and individual id like those in Arab295Line.fam)
