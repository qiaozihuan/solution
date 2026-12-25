我们可以尝试枚举 $l$，然后对于每个人 $i$，我们都可以把分数刻画成：$\sum a_{i,j} - \sum\limits_{a_{i,j}\gt l} a_{i,j} + \sum\limits_{a_{i,j}\gt l}\times l$。

注意到只关心 $a_{i,j}\gt l$ 是否成立，所以比较两个人的时候，有用的只有 $\mathcal O(m)$ 个区间。

因此，枚举两个人，$i$ 可以打赢 $j$ 当且仅当 $k_i\times l+b_i\lt k_j\times l+b_j$。显然可以解这个不等式，分讨一下即可。

这个实现有点坑，主要是 C++ 取整的一些问题，可以考虑使用如下代码实现真实的上下取整：

```cpp
ll floor_div(ll a, ll b)
{
    ll q = a / b, r = a % b;
    if (r && ((r > 0) != (b > 0)))
        q--;
    return q;
}
ll ceil_div(ll a, ll b)
{
    ll q = a / b, r = a % b;
    if (r && ((r > 0) == (b > 0)))
        q++;
    return q;
}
```

把这些算出来的可行区间拎出来，每个区间就代表，如果 $l$ 在这个区间内那么 $i$ 可以打赢 $j$。其实就是要选出若干个区间使得有交并且区间数量最多，这个就是找一个位置使得最多区间覆盖它，差分一下扫一遍即可。

时间复杂度 $\mathcal O(n^2m\log nm)$。显然可以通过精细实现去掉这个 $\log$。不过我直接这么写洛谷上 3s 过了，时限是 6s，其实问题不大。
