| Command             | Explanation                |
| ------------- |:-------------:|
| Ri := z<br>Ri := Rj<br>Ri := (Rj)      | register i is, accordingly to the command, set to either the integer z, the value of the register j or the value of register k where k is the value of register j |
| (Ri) := z<br>(Ri) := Rj<br>(Ri) := (Rj) | let m be the value of register i, then analogously register m is accordingly to the command set to either the integer z, the value of the register j or the value of register k where k is the value of register j |
| Ri := A op B<br>(Ri) := A op B      | A,B∈{z,Rj,(Rj)}, op∈{+,-,*,/}, after execution of the operation, the result will be written in either register i or register m (accordingly to the command, m as above) |
| GOTO Li      | there can be a label before a line (e.g. L4 R1 := 5), with the help of this command a program can, without any constraint, go to label i |
| GGZ z, Lj<br>GGZ Ri, Lj<br>GGZ (Ri), Lj      | same as GOTO Lj, but with the constraint that it will only be processed if, accordingly to the command, either an integer z, the value of register i or the value of register m is greater than 0 (GGZ means GOTO if Greater than Zero) |
| GLZ z, Lj<br>GLZ Ri, Lj<br>GLZ (Ri), Lj      | same as GOTO Lj, but with the constraint that it will only be processed if, accordingly to the command, either an integer z, the value of register i or the value of register m is lower than 0 (GLZ means GOTO if Lower than Zero) |
| GZ z, Lj<br>GZ Ri, Lj<br>GZ (Ri), Lj      | same as GOTO Lj, but with the constraint that it will only be processed if, accordingly to the command, either an integer z, the value of register i or the value of register m is equal to 0 (GZ means GOTO if equal to Zero) |
| HALT      | should only be the last command line of a program; signals the end of a program and therefore the RAM stops after processing a HALT command |

(i,j∈N, z,k,m∈Z)