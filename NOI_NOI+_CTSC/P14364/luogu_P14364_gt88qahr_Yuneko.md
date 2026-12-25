我计数咋这么烂。

# 题目链接

[P14364 [CSP-S 2025] 员工招聘 / employ（官方数据）](https://www.luogu.com.cn/problem/P14364)

# 解题思路 & 参考代码

贡献延后计算 trick。

如果没有人会放弃，那么这个题是平凡的，但是现在这个题目增加了一个放弃的条件，我们考虑 dp，并在状态中增加一维来处理有关放弃的条件的东西的状物。

那么我们可以想到 $f_{i,j,k}$ 表示考虑了前 $i$ 天，前 $i$ 天有 $j$ 个人放弃或者被拒绝了，前 $i$ 天有 $k$ 个人满足 $c > j$ 的方案数。

那么此时容易得出前面 $i$ 天选了 $i-k$ 个满足 $c \le j$ 的人。

考虑使用刷表法转移，我们可以进行以下的分讨（为了方便，我们设 $a_i$ 表示满足 $c=i$ 的 $c$ 的数量，$S_i$ 表示满足 $c \le i$ 的 $c$ 的数量）：

- 若 $s_{i+1} = 1$：

  - 此时如果新加入的人是一个 $c \le j$ 的人，那么方案数就是 $S_j - (i-k)$，然后我们枚举前面恰好选了 $l$ 个 $c = j + 1$ 的人，那么此时 $j$ 会加上 $1$，因此有转移（组合数部分即为贡献延后计算，下文同理，不再赘述）：
  $$f_{i,j,k}(S_j - (i - k))\displaystyle\binom{a_{j+1}}{l}\binom{k}{l} l! \to f_{i+1,j+1,k-l}$$
  - 此时如果新加入的人是一个 $c > j$ 的人，那么此时 $j$ 不变，可以直接转移：
  $$f_{i,j,k} \to f_{i+1,j,k+1}$$

- 若 $s_{i+1} = 0$，此时无论加啥人都会被拒绝，因此 $j$ 一定会加上 $1$，那么我们需要枚举前面选了 $l$ 个 $c = j + 1$ 的人，那么有：

  - 此时如果新加入了一个满足 $c \le j + 1$ 的人，方案数为 $S_{j+1} - (i - k) - l$，因此有转移：
  $$f_{i,j,k}(S_{j+1} - (i - k) - l)\displaystyle\binom{a_{j+1}}{l}\binom{k}{l} l! \to f_{i+1,j+1,k-l}$$
  - 此时如果新加入了一个满足 $c > j + 1$ 的人，那么 $k$ 会加上 $1$，因此有转移：
  $$f_{i,j,k} \displaystyle\binom{a_{j+1}}{l}\binom{k}{l}l! \to f_{i+1,j+1,k-l+1}$$

直接朴素转移是 $O(n^4)$ 的，注意到 $\sum l = n$，于是我们可以缩小 $l$ 的枚举范围，时间复杂度减小至 $O(n^3)$。

:::info[参考代码]
```cpp
ll n,m;
string s;
ll a[510],S[510];
int f[510][510][510];
void _clear(){}
void solve()
{
    _clear();
    cin>>n>>m>>s;
    s=' '+s;
    forl(i,1,n)
        a[rd()]++;
    S[0]=a[0];
    forl(i,1,n)
        S[i]=S[i-1]+a[i];
    f[0][0][0]=1;
    forl(i,0,n-1)
        forl(j,0,i)
            forl(k,0,i)
                if(f[i][j][k])
                {
                    if(s[i+1]=='1')
                    {
                        if(S[j]-(i-k)>0)
                            forl(l,0,min(k,a[j+1]))
                                add(f[i+1][j+1][k-l],1ll*f[i][j][k]*(S[j]-(i-k))%mod*C(a[j+1],l)%mod*C(k,l)%mod*fac[l]%mod);
                        add(f[i+1][j][k+1],f[i][j][k]);
                    }
                    else
                    {
                        forl(l,0,min(k,a[j+1]))
                        {
                            if(S[j+1]-(i-k)-l>0)
                                add(f[i+1][j+1][k-l],1ll*f[i][j][k]*(S[j+1]-(i-k)-l)%mod*C(a[j+1],l)%mod*C(k,l)%mod*fac[l]%mod);
                            add(f[i+1][j+1][k-l+1],1ll*f[i][j][k]*C(a[j+1],l)%mod*C(k,l)%mod*fac[l]%mod);
                        }
                    }
                }
    int ans=0;
    forl(i,0,n-m)
        add(ans,1ll*f[n][i][n-S[i]]*fac[n-S[i]]%mod);
    cout<<ans<<endl;
}
```
:::
