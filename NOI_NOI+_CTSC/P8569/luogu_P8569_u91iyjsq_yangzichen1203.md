压位神题。

以下设 $w=64$。

# 1

直接按位考虑，由于区间或为 $1$ 不好统计，统计区间或为 $0$。

维护 $f_{[0,w-1]}$。

$$\begin{cases}ans\to ans-2^k f_k,f_k\to f_k+1&k\in a_i\\f_k\to 0&k\notin a_i\end{cases}$$

时间复杂度 $O(nw)$，期望得分 $30$。

:::success[Code]
```cpp
    For(i,1,n){
        unsigned long long now=READ::read();
        For(c,0,63){
            if((now>>c)&1){
                lst[c]=0;
            }else{
                lst[c]++;
                ans-=(1ull<<c)*lst[c];
            }
        }
    }
```

:::

# 2

对 $f$ 转置，即翻转下标和值，现在只需要维护 $O(\log n)$ 个 $f$ 了。

维护方式就是并行加法，统计贡献。

时间复杂度 $O(n\log n)$，期望得分 $100$。

:::success[Code]
```cpp
    For(i,1,n){
        unsigned long long now=READ::read(),s=(~now);
        For(c,0,23){
            unsigned long long t=s;
            s&=w[c];
            w[c]^=t;
            ans-=(w[c]&(~now))<<c;
            w[c]&=(~now);
        }
    }
```

:::
# 3

我们对序列分治，以尽可能减小每次合并的代价。

对每个分治节点维护左侧的 $f$ 和右侧的 $f$，维护时需要并行乘法，加法，统计贡献。

单侧合并的时间复杂度为 $O(\log^2 n)$，则分治的时间复杂度为

$$T(n)=T\left(\dfrac{n}{2}\right)+O(\log^2 n)$$

时间复杂度 $T(n)=O(n)$，空间复杂度用二进制分组的方式优化到 $O(\log^2 n)$，期望得分 $100$。

代码懒得写了。
