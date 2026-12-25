# 题目链接

[P9197 - [JOI Open 2016] 摩天大楼 / Skyscraper](https://www.luogu.com.cn/problem/P9197)

# 解题思路 & 参考代码

插入 trick 优化 dp。

首先按照 $a_i$ 的大小升序将数字插入原序列中，然后我们考虑对于连续段进行 dp。

记 $f_{i,j,k,0/1/2}$ 表示插入完前 $i$ 个数后，有 $j$ 个连续段，当前 $a$ 的权值为 $k$，有 $l = 0/1/2$ 个边界被连续段挨着的方案数。

接下来我们考虑如何转移，我们设是由 $a_i$ 到 $a_{i+1}$ 的转移，则只需要求出 $a_{i+1} - a_i$ 之间的贡献，记其为 $k' = k + (a_{i+1} - a_i) \times (2j - l)$，**注意，在同一个状态我们只关心连续段的相对位置**，分讨可得以下转移：

- $a_i$ 插入到某一个连续段的开头或结尾，且插入的地方不为边界，此时有转移：
  $$f_{i+1,j,k',l} \gets (2j-l)f_{i,j,k,l}$$
- $a_i$ 插入到某一个连续段的开头或结尾，且插入的地方为边界，此时有转移：
  $$f_{i+1,j,k',l+1} \gets (2-l)f_{i,j,k,l}$$
- $a_i$ 连接了两个连续段，此时有转移：
  $$f_{i+1,j-1,k',l} \gets (j-1)f_{i,j,k,l}$$
- $a_i$ 独立成段，且不为边界，此时有转移：
  $$f_{i+1,j+1,k',l} \gets (j+1-l)f_{i,j,k,l}$$
- $a_i$ 独立成段，且为边界，此时有转移：
  $$f_{i+1,j+1,k',l+1} \gets (2-l)f_{i,j,k,l}$$

那么就做完了，时间复杂度 $O(N^2L)$。

:::info[参考代码]
```cpp
ll n,m;
ll a[110],f[110][110][1010][3];
void solve()
{
    cin>>n>>m;
    forl(i,1,n)
        cin>>a[i];
    sort(a+1,a+1+n);
    if(n==1)
    {
        cout<<1<<endl;
        return ;
    }
    f[0][0][0][0]=1;
    forl(i,0,n-1)
        forl(j,0,n)
            forl(k,0,m)
                forl(l,0,2)
                {
                    ll k2=(j*2-l)*(a[i+1]-a[i])+k;
                    if(!f[i][j][k][l] || j*2<l || k2>m)
                        continue;
                    add(f[i+1][j][k2][l],(j*2-l)*f[i][j][k][l]);
                    add(f[i+1][j][k2][l+1],(2-l)*f[i][j][k][l]);
                    if(j)
                        add(f[i+1][j-1][k2][l],(j-1)*f[i][j][k][l]);
                    add(f[i+1][j+1][k2][l],(j+1-l)*f[i][j][k][l]);
                    add(f[i+1][j+1][k2][l+1],(2-l)*f[i][j][k][l]);
                }
    ll ans=0;
    forl(i,0,m)
        add(ans,f[n][1][i][2]);
    cout<<ans<<endl;
}
```
:::
