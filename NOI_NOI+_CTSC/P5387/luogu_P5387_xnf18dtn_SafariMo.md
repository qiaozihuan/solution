[Cnoi2019 人形演舞](https://www.luogu.com.cn/problem/P5387)

有结论 $\operatorname{SG}(i)=i-2^{\operatorname{highbit}(i)}+1$。


可以在 $\mathcal O(m\log m)$ 复杂度内求出所有 $\operatorname{SG}$ 值。

记 $c_i$ 表示 $\operatorname{SG}(j)=i$ 的个数。

选择 $i$ 个数使它们的异或和为 $j$ 的方案数记为 $f_{i,j}$，则有转移 $f_{i,j}=\sum_{a\operatorname{xor} b=j} c_bf_{i-1,a}$，答案即为 $\sum_{i=1} f_{|V|,i}$。

这样的话，发现每次都可以进行 FWT，但是效率不够优秀。

可以先 FWT 一次，做快速幂 $m$ 次，最后 FWT 回来即可。

这部分的时间复杂度为 $\mathcal O(m \log |V|)$。

综上，总的时间复杂度为 $\mathcal O(m \log m+m \log |V|)$。

[Submission](https://www.luogu.com.cn/record/160407959)
