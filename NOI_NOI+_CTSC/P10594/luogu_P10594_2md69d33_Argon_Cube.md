板。

---

枚举每个团的大小就得到需要求

$$m^{\sum_{d|n}\frac{1}{(\frac nd)!}\binom{n}{d,\cdots}}\pmod {10^9-401}$$

实际上就是求

$$\sum_{d|n}\frac{\binom{n}{d,\cdots}}{(\frac nd)!}\pmod {10^9-402}=\sum_{d|n}\frac{n!}{(d!)^{\frac nd}(\frac nd)!}\pmod {2\times 13\times 5281\times 7283}$$

这样我们对这四个质数分别求一遍值然后 CRT 合并即可。式子具体求法就是直接枚举因数然后 ExLucas，时间复杂度 $\Omicron(\sum_p(p+d(n)\log n))$。
