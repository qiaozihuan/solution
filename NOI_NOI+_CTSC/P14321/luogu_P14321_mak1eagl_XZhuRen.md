贪心显然，考虑暴力 DP。

设 $f_{i,j,0/1}$ 代表前 $i$ 个数选了 $j$ 个 $0$，最后一个数有没有被操作的方案数。

提出奇偶对应的阶乘系数，发现 $0/1$ 一维可以删去（恰好对应取了奇数/偶数个 $0$），直接统计贡献，设 $m=\left \lfloor \frac{n}{2}\right \rfloor$ 如果 $n \equiv 3 \pmod{4}$ 令 $m+1 \to m$，则答案为：

$$S=\sum_{i=1}^{i=n}\sum_{j=0}^{j=\left \lfloor \frac{m}{2}\right \rfloor}{\binom{i}{2j+1}\binom{n-i}{m-(2j+1)}}$$

交换求和符号后，第二段相当于在长度为 $n$ 的序列缝隙中插板 $1$ 次后两边各选择一定数量点，加一后为插板，组合意义得：

$$S=\left \lceil \frac{m}{2}  \right \rceil \binom{n+1}{m+1}$$

```cpp
  in(n);Ans=0;
  int m0=n>>1,m1=m0+1;
  if(n%4==3)swap(m0,m1);
  Ans=((m0+1)/2)*C(n+1,m0+1)%mod;
  Ans=Ans*fac[m1]%mod*fac[m0]%mod;
```
