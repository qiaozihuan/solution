本文已过，稍作修改。

我们先考虑，对于一个固定初始状态 $(a,b)$，如何判断先手是否必胜。这里假设 Alice 是先手，Bob 是后手。不妨设 $a\geq b$。

- 当 $a\geq2b$ 时，Alice 是必胜的。
  - 假设 $(a\bmod b,b)$ 是先手必败的状态，则 Alice 可以一步操作将 $(a,b)$ 转到 $(a\bmod b,b)$，所以 Alice 此时是必胜的。
  - 反之，Alice 可以一次操作得到 $(a\bmod b+b,b)$，那么 Bob 下次操作只能转到 $(a\bmod b,b)$，Alice 仍然必胜。
- 反之，由于策略唯一，可以考虑让 $(a,b)$ 变为 $(b,a-b)$ 并递归求解。

然而这样的暴力做法复杂度不足以通过此题。

通过跑暴力程序打表可以发现，当 $a$ 固定时，对于一个 $b$，其先手胜负性是单调的。换句话说，对于固定的正整数 $a$，存在一个数 $k$，使得对于任意的正整数 $i$，满足当 $i\geq k$ 时，$(a,i)$ 这个状态是 Alice 必胜的；反之则是必败。

考虑如何用上面推出的结论（$a\geq2b$ 时先手必胜）证明这个东西，仍然假设初始状态为 $(a,b)$：

- 当 $a\geq2b$ 即 $\frac{a}{b}\geq2$ 时，Alice 是必胜的。
- 反之，$(a,b)\to(b,a-b)$，并继续递归情况：
  - 当 $b\geq2(a-b)$ 即 $\frac{a}{b}\leq\frac{3}{2}$ 时，Bob 必胜。
  - 反之，$(b,a-b)\to(a-b,2b-a)$ 继续递归：
    - 当 $(a-b)\geq2(2b-a)$ 即 $\frac{a}{b}\geq\frac{5}{3}$ 时，Alice 必胜。
    - 反之，类似地改变状态，继续递归……

容易发现对于每次递归，对应不等式中右侧的分数为相邻两项 fibonacci 数列相除后的结果，以下是推算（其实没啥必要推，比较简单，猜都能猜出来）：

>令 $f_1=a,f_2=b,f_i=f_{i-2}-f_{i-1}(i\geq3)$，此时第 $i$ 次递归时的参数数对就是 $(f_i,f_{i+1})$。
>
>考虑把 $f$ 拆成另外两个数组 $g,h$，其中 $g_i$ 为 $f_i$ 中 $a$ 前面的系数大小，$h_i$ 则为 $b$ 前面的系数大小。那么，$g_1=1,g_2=0,g_i=g_{i-2}-g_{i-1}(i\geq3)$，且 $h_1=0,h_2=1,h_i=h_{i-2}-h_{i-1}(i\geq3)$。
>
>考虑说明 $g$ 与 fibonacci 数列的关系，$h$ 同理。假设这里的 fibonacci 数列 $fib$ 的下标从 $1$ 开始，前两项为 $1,1$。
>
>首先容易得到 $g_3=g_1-g_2=1-0=1$，那么由于 $g_3>g_2$，则 $g_4=g_2-g_3<0$，因为 $g_3>0,g_4<0$，那么 $g_3-g_4>0$，所以 $g_5>0$，以此类推。所以 $g_i(2\nmid i)>0,g_i(2\mid i)\leq0$ 是成立的。
>
>由于上面结论，$g_i=(-1)^{i+1}(|g_{i-2}|+|g_{i-1}|)(i\geq3)$。在求出 $|g_3|=1,|g_4|=1$ 后，可以得到 $|g_i|=fib_{i-2}(i\geq5)$，所以 $g_i=(-1)^{i+1}fib_{i-2}(i\geq3)$。
>
>同理 $h_i=(-1)^ifib_{i-1}(i\geq2)$，那么 $f_i=(-1)^{i+1}(fib_{i-2}a-fib_{i-1}b)$。
>
>$i<4$ 时，手推已经把不等式化简结果算出来了。下面考虑 $i\geq4$ 时，如何证明不等式化简后，右边的分数为 fibonacci 相邻两项相除。考虑证明 $2\mid i$ 的情况，实际上 $2\nmid i$ 的情况只有不等号方向改变。
>
>通过 $f$ 与 $fib$ 的关系式，代入不等式可以得到 $(fib_{i-3}+2fib_{i-2})a\geq(fib_{i-2}+2fib_{i-1})b$，移项得 $\frac{a}{b}\geq\frac{3fib_{i-2}+2fib_{i-3}}{2fib_{i-2}+fib_{i-3}}=\frac{fib_{i+1}}{fib_i}$。

而对于 fibonacci 数列，其相邻两项相除后的结果无限趋近于黄金比例数，即 $\frac{1+\sqrt5}{2}$，具体可以看网上证明。如果是考场上，你不知道这个结论，你亦然可以用 python 跑比较大的相邻两个 fibonacci 数，然后相除，误差也是比较小的。

所以，枚举每个 $a$，判断 $b\geq\frac{1+\sqrt5}{2}$ 的 $b$ 的总数即可。

```cpp
#define fo(i,l,r) for(int i=l;i<=r;i++)
const double alpha=(1+sqrt(5))/2.0;
void solve(){
    int al,ar,bl,br,rs=0;
    cin>>al>>ar>>bl>>br;
    fo(i,al,ar){
        int x=ceil(i*alpha);
        if (x<=bl) rs+=br-bl+1;
        else if (x<=br) rs+=br-x+1;
    }
    fo(i,bl,br){
        int x=ceil(i*alpha);
        if (x<=al) rs+=ar-al+1;
        else if (x<=ar) rs+=ar-x+1;
    }
    cout<<rs<<'\n';
}
```
