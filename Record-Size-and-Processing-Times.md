Running a set of MARC21 records through a simple XML conversion, using a scala script with marc4j to handle the MARC data.  A simple scala script is in this gist:
- https://gist.github.com/darrenleeweber/cd95783f7f4a4ea88059ade8c246505b

Another scala script to use a spark RDD is in this gist:
- https://gist.github.com/Maatary/e34af21f51138ea5b6fbbb8bfa26f2f0

SirsiDynix has a max limit to the MARC21 binary file:  approx. 64Kb

```
**** Records Processed:
12024

**** MARC21 Binary record length (MARC leader - bytes):
tot: 19920759
min: 606
max: 4420
avg: 1656

**** Records I/O and XML conversion timing (nanosec):
min: 156254
max: 131967224
avg: 370986

**** JVM total memory used (bytes):
27556864
```

The approximate JVM overhead per record is
```
// JVM_mem - Marc_mem = Overhead_mem
27556864 - 19920759 = 7636105

// Overhead_mem / Nrecords
7636105 / 12024 = 635
```

Putting all the Casalini XML files through `wc -c` to count the bytes and getting a total, divided by the number of files, gives `283839398 / 36078 = 7867` bytes or about 8Kb.

Putting all the Casalini Bibframe2-RDF files through `wc -c` to count the bytes and getting a total, divided by the number of files, gives `524519015 / 36074 = 14540` bytes or about 15Kb.

In summary, average record size estimates are:
```
MARC21 binary:   2 Kb
MARC-XML     :   8 Kb
Bibframe2-RDF:  15 Kb
---------------------
Total        :  25 Kb
```
