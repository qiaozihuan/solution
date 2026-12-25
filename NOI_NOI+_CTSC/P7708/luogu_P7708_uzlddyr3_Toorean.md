可爱莫队模板题。

> 给出序列 $a$，可以进行单点赋值，交换两个值，查询值操作。给出该操作序列 $B$，并有多次询问 $[l,r]$，表示在进行 $i\in[l,r]$ 中的 $B_i$ 操作后查询操作之和，各查询相互独立。

单点赋值 $a_i\gets k$ 不好写，可以视作在序列末尾再塞一个元素 $a_{n+1}=k$，然后交换。

考虑莫队。在此讨论一下交换的性质：

- 若向左拓展 $[l,r]\to[l-1,r]$ 的是交换操作 $(i,j)$。受到影响的应为交换后最终映射到原序列上 $a_i,a_j$ 的数。设 $a'_i=a_{b_i}$，其中 $a'$ 是交换后的序列，$a$ 为原始序列。只需交换 $b_x=i,b_y=j$ 的 $b_x,b_y$ 即可，额外维护 $c_i=k$ 表示 $b_k=i$，同时更新。 
- 若向右拓展 $[l,r]\to[l,r+1]$ 的是交换操作 $(i,j)$。受到影响的应为 $a'$ 序列的 $a'_i,a'_j$，直接交换 $b_i,b_j$ 以及对于的 $c$ 即可。

撤销相当于再次进行了该操作，承接上述操作即可。新增的查询操作也较为简单。

另外，考虑以上拓展操作对已有查询的影响。注意到实际上难以维护直接 $a'_i$，用 $b_i$ 的映射方式维护更优。设 $t_i$ 表示 $b_i$ 被询问的次数，

- 向左拓展，新增交换 $(i,j)$ 的影响。考虑维护 $t_i$ 表示 $a_i$ 被查了多少次，将答案对应更新：$ans\gets ans-t_i\cdot a_{i}-t_j\cdot a_{j}+ t_j\cdot a_{i}+t_i\cdot a_{j}$，后直接交换 $(t_i,t_j)$；
- 向右拓展，新增交换 $(i,j)$ 的影响。对答案没有实质影响，只用进行上述交换即可。

查询的话直接更新对应的 $t_i$ 以及 $ans$ 即可。

```cpp
int l = 1, r = 0;
for (int i = 1; i <= q; i ++) {
    auto [ql, qr, sb, id] = qry[i];
    while (l > ql) {
        -- l;
        if (opt[l] == 3) ans += a[ o1[l] ], t[ o1[l] ] ++;
        else {
            int x = o1[l], y = o2[l];
            ans += (a[x] - a[y]) * (t[y] - t[x]);
            swap (t[x], t[y]);
            swap (b[ c[x] ], b[ c[y] ]);
            swap (c[x], c[y]);
        }
    }
    while (r < qr) {
        r ++;
        if (opt[r] == 3) ans += a[ b[ o1[r] ] ], t[ b[ o1[r] ] ] ++;
        else {
            int x = o1[r], y = o2[r];
            swap (b[x], b[y]);
            swap (c[b[x]], c[b[y]]);
        }
    }
    while (l < ql) {
        if (opt[l] == 3) ans -= a[ o1[l] ], t[ o1[l] ] --;
        else {
            int x = o1[l], y = o2[l];
            ans += (a[x] - a[y]) * (t[y] - t[x]);
            swap (t[x], t[y]);
            swap (b[ c[x] ], b[ c[y] ]);
            swap (c[x], c[y]);
        } 
        l ++;
    }
    while (r > qr) {
        if (opt[r] == 3) ans -= a[ b[ o1[r] ] ], t[ b[ o1[r] ] ] --;
        else {
            int x = o1[r], y = o2[r];
            swap (b[x], b[y]);
            swap (c[b[x]], c[b[y]]);
        }
        r --;
    }
    res[id] = ans;
}
```
