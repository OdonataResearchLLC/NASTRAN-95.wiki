The Programmer's Manual is currently a place to document the existing code base as it is audited and modernized. It also serves as a running commentary on ideas for modernization of the data structures as well as the code base in general.

## Plan of Attack
1. Make the minimum updates necessary to run all of the demonstration input.
2. Modernize the program level code in the `mds` directory. Treat the code in `mis` that compiles to `libnastran.a` as fixed to the greatest extent possible. There will be modifications from the `mds` level, for example data structures, that will drive changes in the `mis` code. But, the intent is not to initiate any modernization at the `mis` level.
3. Once the program level code is modernized, modernize the organization and data structures in the `mis` code to use modern data structures, facilitate extensions, and use 3rd party libraries (i.e. linear algebra, OpenMP, OpenCL).
4. Extend and Improve

## Observations
* Hollerith constants are used extensively throughout the code base and need to be replaced with characters.
* Integers are frequently used to store `CHARACTER*4` data and this is causing issues. It may be an issue with using a 64-bit compiler, but it might as well be fixed now.
* Machine specific code needs to be replaced with platform independent code.
* Need to simplify memory management and replace custom management routines with standard Fortran 95 methods.

## File Control Block (FCB)
The File Control Block (FCB) is used by the NASTRAN program code in the `mds` directory. The main issue with the `FCB` array is that it is an integer array, but elements 13 and 14 are used to store character data. The format of the `FCB` was taken from the file `mis/gnfiat.f`.
```Fortran
        INTEGER  FCB
        COMMON / FCB  / FCB(17,MAXFCB)
```
<table>
  <caption>Format of the FCB</caption>
  <tr><th>Index</th><th>Description</th><th>Notes</th></tr>
  <tr><td>1</td><td>Open Flag (0 - Read, 1 - Write)</td><td></td></tr>
  <tr><td>2</td><td>Buffer Address</td><td></td></tr>
  <tr><td>3</td><td>Current Logical Record (CLR)</td><td></td></tr>
  <tr><td>4</td><td>Current Block Number</td><td></td></tr>
  <tr><td>5</td><td>First Block Number on External File</td><td></td></tr>
  <tr><td>6</td><td>Last Block Number on External File</td><td></td></tr>
  <tr><td>7</td><td>Number of Blocks Allocated to this File</td><td></td></tr>
  <tr><td>8</td><td>Flag for Writing the First Column on File (0-NO, 1-YES)</td><td></td></tr>
  <tr><td>9</td><td>Index to First In-Memory Block</td><td></td></tr>
  <tr><td>10</td><td>Index to Last In-Memory Block</td><td></td></tr>
  <tr><td>11</td><td>Index to Current In-Memory Block</td><td></td></tr>
  <tr><td>12</td><td>Original Buffer Address (ON Open)</td><td></td></tr>
  <tr><td>13,14</td><td>DMAP File Name</td><td>Implicit coercion of CHARACTER*4 data to each integer element</td></tr>
  <tr><td>15</td><td>Open Flag for External File</td><td></td></tr>
  <tr><td>16</td><td>Total Number of Strings in this Matrix</td><td></td></tr>
  <tr><td>17</td><td>Total Number of Terms in this Matrix</td><td></td></tr>
</table>

## MSGX Common Block
The `MSGX` common block in the `mis` directory causes a segmentation fault trying to implicitly convert integer to character data in `SUBROUTINE MESAGE`.
```Fortran
      COMMON /MSGX  / N,M,MSG(4,1)
```
<table>
  <caption>MSGX Common Block</caption>
  <tr><th>Variable</th><th>Implicit Type</th><th>Data Type</th><th>Description</th></tr>
  <tr><td>N</td><td>Integer</td><td>Integer</td><td>Current number of messages stored</td></tr>
  <tr><td>M</td><td>Integer</td><td>Integer</td><td>Maximum number possible</td></tr>
  <tr><td>MSG(1,I)</td><td>Integer</td><td>Integer</td><td>Number</td></tr>
  <tr><td>MSG(2,I)</td><td>Integer</td><td>Integer</td><td>Parameter</td></tr>
  <tr><td>MSG(3,I)</td><td>Integer</td><td>Character*4</td><td>Name(1:4)</td></tr>
  <tr><td>MSG(4,I)</td><td>Integer</td><td>Character*4</td><td>Name(5:8)</td></tr>
</table>
