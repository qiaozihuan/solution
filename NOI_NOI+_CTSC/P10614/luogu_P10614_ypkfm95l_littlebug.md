## Solution

dp 套 dp 典题。考虑算 LCS 中的那个 dp：

> 设 $g_{i,j}$ 为 $s_{1 \sim i}$ 与 $t_{1 \sim j}$ 的 LCS，有转移：
> $$g_{i,j} = \min (g_{i-1,j} , g_{i,j-1} , g_{i-1,j-1} + [s_i = t_j])$$

可以发现，每个 $g_{i,j}$ 与 $g_{i,j+1}$ 要不相等，要不后者比前者多 $1$，于是对于 $g_i$ 进行差分后可以得到一个只包含 $0,1$ 的数组，同时原数组和差分数组构成双射关系，于是直接转换是可以的。这个 dp 还有一个性质就是，如果要求 $g_i$，只需要知道 $g_{i-1}$、$t$ 与 $s_i$ 即可。

然后考虑设计状压 dp。设 $f_{i,s}$ 为长度为 $i$，与模式串 $b$ 进行 LCS 的 dp 所构成的 $g_{n}$ 的差分数组为 $s$，的方案数。那么转移就是显然的了，先从小到大枚举 $i$，然后枚举 $s$，然后考虑下一个位置填哪个字母即可，再现场把 $g_{i+1}$ dp 出来，设得到的差分数组为 $t$，那么则有转移：

$$
f_{i+1,t} \gets f_{i+1,t} + f_{i,s}
$$

于是这样做就可以了。

统计答案的时候，一个 $s$ 所对应的 LCS 长度显然就是 ${\rm popc}(s)$。

需要注意两个优化剪枝，一是可以把 $f_{i,s}$ 为 $0$ 的状态直接剪掉，因为这部分起不到任何作用；二是可以把每个 $s,c$（$s$ 为差分数组，$c$ 为在末尾加的字符）在 LCS 的 dp 后对应的 $s'$ 预处理出来或者记忆化（我采用的是记忆化），避免重复做同样的事。

## Code

```cpp
string base;
int n,m,f[2][1<<16],g[2][17],ans[17],nxt[1<<16][4],to[200];

il void dp(int flag,int s,char c,int v)
{
    if(nxt[s][to[c]]!=-1) return add(f[flag][nxt[s][to[c]]],v);
    
    rep(i,0,n-1) g[0][i+1]=(s>>i&1)+g[0][i];
    rep(i,1,n) g[1][i]=max({g[1][i-1],g[0][i],g[0][i-1]+(c==base[i])});

    int t=0;
    rep(i,0,n-1) t|=g[1][i+1]-g[1][i]<<i;
    add(f[flag][t],v);
    nxt[s][to[c]]=t;
}

il void solve(int __Ti)
{
	to['A']=0,to['C']=1,to['G']=2,to['T']=3;
	
    read(base),read(m),n=base.size(),base="$"+base;

    memset(f,0,sizeof(f)),memset(ans,0,sizeof(ans)),memset(nxt,-1,sizeof(nxt));
    f[0][0]=1;
    
    bool flag=0;
    rep(i,0,m-1)
    {
        rep(s,0,(1<<n)-1) f[!flag][s]=0;
        rep(s,0,(1<<n)-1)
        {
            dp(!flag,s,'A',f[flag][s]);
            dp(!flag,s,'C',f[flag][s]);
            dp(!flag,s,'G',f[flag][s]);
            dp(!flag,s,'T',f[flag][s]);
        }
        flag=!flag;
    }

    rep(s,0,(1<<n)-1) add(ans[popc(s)],f[m&1][s]);
    rep(i,0,n) write(ans[i],'\n');
}
```

---

华风夏韵，洛水天依！
