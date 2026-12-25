> 给定一个长为 $n$ 的序列 $a$，每个位置是一个变换 $x=|x-a_i|$，每次查询给出一个区间 $[l,r]$ 和一个值 $v$，依次令 $i$ 从 $l$ 到 $r$ ，访问每个元素 $a_i$，将 $v$ 变为 $|v-a_i|$，求结束后的 $v$ 的值。
>
> $n,m,a_i,v\le 10^5$。

注意到每次操作后，值域仍然为 $[0,10^5]$。考虑对每个块，预处理出 $f_{i}$ 表示 $i$ 经过块的变换后的值。

初始时 $f_v=v$，对于块的新操作 $a_i$。把 $f_v<a_i$ 视作 $-f_v+a_i$，把 $f_v\ge a_i$ 的视作 $f_v-a_i$。你发现这就是第二分块，我们希望维护一个块的复杂度只与值域有关，考虑延续第二分块的做法，用并查集维护。

那么分别考虑块内最值，设当前最大值为 $A$，最小值为 $B$，对于一次操作 $a_i$：

- 若 $a_i-B<A-a_i$，考虑将 $v\in [B,a_i]$ 都连边 $(f_{v},f_{2a_i-v})$，再打个全体 $-a_i$ 的标记。需要处理的值域大小减小了 $a_i-B$。
- 若 $a_i-B\ge A-a_i$，考虑将 $v\in [a_i,A]$ 连边 $(f_v,f_{2a_i-v})$，打个全体 $\times -1+a_i$ 的标记。需要处理的值域大小减小了 $A-a_i$。

另外，每次的 $a_i$ 如果与 $[B,A]$ 无交，那么可以直接特判后打标记，无需进行并查集的连接操作。

注意到每个值都仅进行了一次主动连边操作，因此一个块的复杂度是 $\mathcal O(V\alpha (V))$，后面并查集的复杂度可以看作常系数。设 $n,m,V$ 同阶，总复杂度为 $\mathcal O(n\sqrt n)$。

对于上述问题的具体实现可以将操作 $a_i$ 视作折痕，一次操作相当于将数轴以 $a_i$ 为轴对称。分别对乘法标记的正负以及对折方向这些情况具体分析即可。

```cpp
void prework () {
    cnt = (n + B - 1) / B;
    DSU dsu (1e5);
    for (int i = 1; i <= cnt; i ++) {
        L[i] = R[i - 1] + 1;
        R[i] = min (n, L[i] + B - 1);
        dsu.init ();
        int mul = 1, add = 0, B = 0, A = 1e5;
        for (int j = L[i]; j <= R[i]; j ++) {
            bel[j] = i; int v = a[j];
            int t = mul * (v - add);
            
            if (t <= B) { 
                if (mul == 1) add -= v;         
                else add = v - add, mul = 1; 
            } 
            else if (t >= A) {
                if (mul == 1) add = v - add, mul = -1; 
                else add -= v;                             
            }
            else {
                if (t - B < A - t) {
                    for (int k = B; k < t; k ++) dsu.unite (k, 2 * t - k);
                    B = t; 
                    if (mul == 1) add -= v; 
                    else add = v - add, mul = 1;
                } else {
                    for (int k = t + 1; k <= A; k ++) dsu.unite (k, 2 * t - k);
                    A = t;
                    if (mul == 1) add = v - add, mul = -1;  
                    else add -= v;
                }
            } 
        }
        for (int v = 0; v <= 1e5; v ++) f[v][i] = mul * dsu.find (v) + add;
    }
}
```
