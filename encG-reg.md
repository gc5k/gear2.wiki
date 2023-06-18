~~~~~~~~~
gear --enc --bfile ArabLine295 --extract Arab_extract_chr2.txt --force-ref-allele Arab_ref_allele.txt --out a1
gear --enc --bfile ArabLine295 --extract Arab_extract_chr2.txt --force-ref-allele Arab_ref_allele.txt --enc-k 100 --out a2
gear --enc-reg --bfile ArabLine295 --enc-f1 a1.enc --enc-f2 a2.enc --out c #--bfile is not really used for this command.
~~~~~~~~~~~

