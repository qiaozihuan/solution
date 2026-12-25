令 $s=\sum\limits_{i=1}^{N} E_i$，$q=\sum\limits_{i=1}^{N} E_i^2$。容易证明 $s\equiv q \pmod{2}$。故 $s\not\equiv q \pmod{2}$ 一定无解。  
先把 $s^2=q$ 的情况判掉。  
考虑 $k=1$ 时的情况，设增添的数为 $x$，则有 $(s+x)^2=q+x^2$。即 $2sx+(s^2-q)=0$，解得 $x=\dfrac{q-s^2}{2s}$。若 $2s\nmid q-s^2$ 则无解。  
若 $k=2$，设增添的两个数为 $x$ 和 $y$，则有 $(s+x+y)^2=q+x^2+y^2$，即 $2xy+2sx+2sy+(s^2-q)=0$。取 $x=1-s,y=\dfrac{q+s^2-2s}{2}$。在 $s\equiv q \pmod{2}$ 时一定有解。所以对于 $k>2$ 时的情况也可以使用此构造方法。
