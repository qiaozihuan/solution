对于每一位，我们发现只有最后一次有效操作（$\text{and}\ 0$ 或者 $\text{or} \ 1$）是有用的。这提示我们倒着做。

倒着做的时候，我们设状态 $p$ 表示当前哪些位已经有了最后一次的有效操作。显然，如果 $y$ 在这一位为 1，那么这个有效操作必须是 $\text{or}\ 1$，否则必须是 $\text{and}\ 0$。

如果我们要从状态 $p$ 开始再添加一次操作变成 $p'$ 状态，需要满足：如果这个操作是 $\text{and}\ a_i$，那么如果某一位 $a_i$ 为 0，$y$ 为 1，那么 $p$ 的这一位必须为 1；如果是 $\text{or}\ b_i$，那么如果某一位 $b_i$ 为 1，$y$ 为 0，那么 $p$ 的这一位也必须为 1；$p'$ 则等于 $p$ 或上这个操作的有效位。

对于每个 $a_i$，我们新建两个数组 $a^0_i$，$a^1_i$ 表示如果要进行这个操作，需要满足 $a_i^0\sube p$，操作完后 $p$ 的值会或上 $a^1_i$。对于 $b_i$ 我们也是同理。设 $f_p$ 达到状态 $p$ 至少需要多少花费，转移就是枚举需要添加的操作。显然这样是过不去的。

注意到一点：$a^0_i$，$b^1_i$ 只会在 $y$ 为 1 的那一位有值，而 $a_i^1$，$b^0_i$ 只会在 $y$ 为 0 的那一位有值。这提示我们对于 $y$ 为 0 和为 1 的位分开考虑。

设 $A_{s,t}$ 表示满足 $a^0_i=s$，$t\sube a^1_i$ 的最小 $c_i$；$B_{x,y}$ 也同理。可以通过高维前缀和做到 $O(k2^k)$。

设 $f_{s,t}$ 表示 $p$ 在 $y$ 为 0 的位为 $s$，在 $y$ 为 1 的位为 $t$ 的最小花费。转移枚举 $s,t$ 的子集 $s',t'$，看看能否从 $A_{t',s\oplus s'}+f_{s',t}$ 和 $B_{s',t\oplus t'}+f_{s,t'}$ 转移过来。复杂度是枚举子集的 $O(3^k)$。

统计答案：最终的状态必须满足其包含 $x\oplus y$。找到所有满足条件的状态中 $f$ 最小的即可。如果没有就输出 -1。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define lowbit(x) (x&-x)
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=1e5,inf0=1e9+7;
const ll inf=1e18;

int n,m,m0,m1,X,Y,lim,t0[Maxn+5],t1[Maxn+5],l0,l1;
int a[Maxn+5],b[Maxn+5],c[Maxn+5],d[Maxn+5];
vector<int> va[Maxn+5],vo[Maxn+5];
vector<ll> f[Maxn+5];

inline void Clear()
{
    For(i,0,l1) vector<int>().swap(va[i]);
    For(i,0,l0) vector<int>().swap(vo[i]),vector<ll>().swap(f[i]);
    For(i,0,lim) t0[i]=t1[i]=0; m0=m1=0;
}
inline void Solve()
{
    cin>>n>>m>>X>>Y; lim=(1<<m)-1;
    For(i,1,n) cin>>a[i];
    For(i,1,n) cin>>b[i];
    For(i,1,n) cin>>c[i];
    For(i,1,n) cin>>d[i];
    For(i,0,m-1) if(Y&(1<<i)) t1[1<<i]=(1<<m1++);
                 else t0[1<<i]=(1<<m0++);
    For(i,1,lim)
    {
        int x=lowbit(i),y=(x^i);
        if(y) t1[i]=t1[x]|t1[y],t0[i]=t0[x]|t0[y];
    }
    l0=(1<<m0)-1,l1=(1<<m1)-1;
    For(i,0,l1) va[i].resize(l0+3);
    For(i,0,l0) vo[i].resize(l1+3),f[i].resize(l1+3);
    For(i,0,l1) For(j,0,l0) va[i][j]=vo[j][i]=inf0,f[j][i]=inf;
    For(i,1,n)
    {
        int f0=0,f1=0; f0=(Y&(lim^a[i])),f1=((lim^Y)&(lim^a[i]));
        va[t1[f0]][t0[f1]]=min(va[t1[f0]][t0[f1]],c[i]);
    }
    For(i,1,n)
    {
        int f0=0,f1=0; f0=((lim^Y)&b[i]),f1=(Y&b[i]);
        vo[t0[f0]][t1[f1]]=min(vo[t0[f0]][t1[f1]],d[i]);
    }
    For(i,0,l1) Rof(j,l0,0) if(va[i][j]<inf)
        For(k,0,m0-1) if(j&(1<<k)) va[i][j^(1<<k)]=min(va[i][j^(1<<k)],va[i][j]);
    For(i,0,l0) Rof(j,l1,0) if(vo[i][j]<inf)
        For(k,0,m1-1) if(j&(1<<k)) vo[i][j^(1<<k)]=min(vo[i][j^(1<<k)],vo[i][j]);
    f[0][0]=0;
    For(i,0,l0) For(j,0,l1)
    {
        for(int k=i;;k=(k-1)&i)
        {
            for(int l=j;l;l=(l-1)&j) if(vo[k][l]<inf0)
                f[i][j]=min(f[i][j],f[i][j^l]+vo[k][l]);
            if(!k) break;
        }
        for(int k=j;;k=(k-1)&j)
        {
            for(int l=i;l;l=(l-1)&i) if(va[k][l]<inf0)
                f[i][j]=min(f[i][j],f[i^l][j]+va[k][l]);
            if(!k) break;
        }
    }
    int f0=t0[(X^Y)&(lim^Y)],f1=t1[(X^Y)&Y]; ll ans=inf;
    For(i,0,l0) For(j,0,l1) if((i&f0)==f0 && (j&f1)==f1) ans=min(ans,f[i][j]);
    if(ans>=inf) cout<<-1<<endl; else cout<<ans<<endl;
    Clear();
}

int main()
{
    int T; cin>>T;
    while(T--) Solve();
    return 0;
}
```
