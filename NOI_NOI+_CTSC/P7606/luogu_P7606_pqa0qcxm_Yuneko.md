# 题目链接

[P7606 [THUPC 2021] 混乱邪恶](https://www.luogu.com.cn/problem/P7606)

# 解题思路 & 参考代码

首先这个三维平面上的操作显然可以转化为二维平面上，具体的：

- $(x,y) \to (x+1,y)$；
- $(x,y) \to (x+1,y+1)$；
- $(x,y) \to (x,y+1)$。

反方向同理。

这是一个背包状物的 dp，$f_{i,x,y,l,g}$ 表示考虑完前 $i$ 次操作，此时坐标在 $(x,y)$，当前 $L,G$ 的值是否可以分别等于 $l,g$。

朴素实现 dp 实现是 $O(n^3p^2)$ 的，bitset 优化一下可以 $O(\displaystyle\frac{n^3p^2}{w})$。

考虑优化，我们随机打乱 $a$ 序列，那么思考以下发现此时关于一种合法的构造 $|x|,|y|$ 的值不会很大。

具体的，把二维坐标拆成两个序列 $a,b$，$a,b$ 序列是独立的，于是我们只需要考虑 $a$ 序列的情况，发现这等价于一个所有值都在 $[-1,1]$ 之间随机的整数序列，根据经典结论，前缀和值域是 $O(\sqrt{n})$ 级别的。

于是我们 $x,y$ 这两维只需要开到 $20$ 进行转移即可轻松通过，正确率容易分析是对的。

时间复杂度 $O(\displaystyle\frac{n^2p^2}{w})$。

:::info[参考代码]
实现实际上用的顺序是 $f_{i,l,g,x,y}$。
```cpp
ll n,m,L,G;
ll a[110][12];
bitset<40>f[2][102][102][40];
ll get(ll x,ll y)
{
    if(x>=y)
        return x-y;
    return x-y+m;
}
void solve()
{
    cin>>n>>m;
    forl(i,1,n)
    {
        forl(j,0,11)
            cin>>a[i][j];
        swap(a[i],a[rand_lr(1,i)]);
    }
    cin>>L>>G;
    f[0][0][0][20][20]=1;
    forl(i,1,n)
        forl(j,0,m-1)
            forl(k,0,m-1)
                forl(x,1,38)
                    f[i&1][j][k][x].reset(),
                    f[i&1][j][k][x]|=f[i-1&1][get(j,a[i][0])][get(k,a[i][1])][x-1],
                    f[i&1][j][k][x]|=f[i-1&1][get(j,a[i][2])][get(k,a[i][3])][x-1]>>1,
                    f[i&1][j][k][x]|=f[i-1&1][get(j,a[i][4])][get(k,a[i][5])][x]>>1,
                    f[i&1][j][k][x]|=f[i-1&1][get(j,a[i][6])][get(k,a[i][7])][x+1],
                    f[i&1][j][k][x]|=f[i-1&1][get(j,a[i][8])][get(k,a[i][9])][x+1]<<1,
                    f[i&1][j][k][x]|=f[i-1&1][get(j,a[i][10])][get(k,a[i][11])][x]<<1;
    if(f[n&1][L][G][20][20])
        cout<<"Chaotic Evil\n";
    else
        cout<<"Not a true problem setter\n";
}
```
:::
