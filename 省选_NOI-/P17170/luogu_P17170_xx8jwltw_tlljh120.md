# P17170 未来 题解

题意简述：

给你个 $n \times m$ 的矩阵 $A$。

初始时有一个全零矩阵 $B$。

可以进行对它任意次操作：
- 选择一行，并选择个整数 $x$ $(0 \le x \le R_i)$，将这一行的所有元素都异或上 $x$。
- 选择一列，并选择个整数 $x$ $(0 \le x \le C_j)$，将这一列的所有元素都异或上 $x$。

让你看看能否通过若干次操作使 $B$ 变成 $A$。如果可以，输出最少需要的操作次数；否则输出 $-1$。

---

**前置知识**：数学建模和贪心、差分优化、位运算。

看到这道题，首先肯定不能直接去做，肯定是需要利用某些特殊性质来个特殊的做法才能做出来。

考虑异或有线性性质，不难想到把矩阵转换成为对行列限制的区间交和差分扫描优化。

那么我们就很容易能够想到这题的正解：先通过矩阵一致性检查，将操作等价为对每行每列赋予一个异或值，然后发现存在一个公共偏移量 $t$ 可同时改变所有行列值而不影响矩阵；然后对每个行列限制，将 $t$ 的可取范围转化为一个连续区间，取所有区间的交集得到可行域；如果为空则无解，否则操作次数就由基础次数（每个正限制行列贡献 $1$ 次）加上一个分段修正函数构成，这个函数在 $t$ 变化时仅在某些关键点（区间端点和 $x=0$ 处）改变，于是直接差分事件在可行区间上扫描即可找到这个修正函数的最小值，从而得到最少操作次数。

:::success[AC Code]
```cpp
#include <bits/stdc++.h>
#define ll long long
#define pii pair<ll,ll>
using namespace std;
ll T;
inline ll bitlen(ll x)
{
    if(x==0) return 0;
    ll len=0;
    while(x)
    {
        len++; 
        x>>=1; 
    }
    return len;
}
int main()
{
    cin>>T;
    while(T--)
    {
        ll n,m;
        cin>>n>>m;
        vector<ll> r(n+1),c(m+1);
        for(ll i=1;i<=n;i++)
        {
            cin>>r[i];
        }
        for(ll i=1;i<=m;i++)
        {
            cin>>c[i];
        }
        vector<vector<ll>> A(n+1,vector<ll>(m+1));
        for(ll i=1;i<=n;i++)
        {
            for(ll j=1;j<=m;j++)
            {
                cin>>A[i][j];
            }
        }
        bool f=1;
        for(ll i=1;i<=n&&f;i++)
        {
            for(ll j=1;j<=m;j++)
            {
                if(A[i][j]^A[i][1]^A[1][j]^A[1][1]) f=0;
            }
        }
        if(!f)
        {
            cout<<-1<<"\n";
            continue;
        }
        vector<ll> r1(n+1),c1(m+1);
        for(ll i=1;i<=n;i++)
        {
            r1[i]=A[i][1];
        }
        for(ll i=1;i<=m;i++)
        {
            c1[i]=A[1][1]^A[1][i];
        }
        ll L=0,R=(1LL<<30)-1;
        for(ll i=1;i<=n;i++)
        {
            if(r[i]==0)
            {
                L=max(L,r1[i]);
                R=min(R,r1[i]);
            }
            else
            {
                ll p=bitlen(r[i]),mask=((1LL<<30)-1)^((1LL<<p)-1),low=r1[i]&mask,high=low+(1LL<<p)-1;
                L=max(L,low);
                R=min(R,high);
            }
        }
        for(ll i=1;i<=m;i++)
        {
            if(c[i]==0)
            {
                L=max(L,c1[i]);
                R=min(R,c1[i]);
            }
            else
            {
                ll p=bitlen(c[i]),mask=((1LL<<30)-1)^((1LL<<p)-1),low=c1[i]&mask,high=low+(1LL<<p)-1;
                L=max(L,low);
                R=min(R,high);
            }
        }
        if(L>R)
        {
            cout<<-1<<"\n";
            continue;
        }
        ll sumr=0,sumc=0;
        for(ll i=1;i<=n;i++) if(r[i]>0) sumr++;
        for(ll i=1;i<=m;i++) if(c[i]>0) sumc++;
        vector<pii> shijian;
        auto add=[&](ll po,ll de)
        {
            if(po<L||po>R)
            {
                return;
            }
            shijian.push_back({po,de});
        };
        for(ll i=1;i<=n;i++)
        {
            if(r[i]>0)
            {
                ll ri=r1[i],Ri=r[i];
                for(ll k=0;k<30;++k)
                {
                    if((Ri>>k)&1) continue;
                    ll mask_high=(((1LL<<30)-1))^((1LL<<(k+1))-1),base_high=(ri^Ri)&mask_high,bit_k=((ri^Ri)>>k)&1,t_bit=bit_k^1,base=base_high|(t_bit<<k),l=base,r=base+(1LL<<k)-1;
                    l=max(l,L);
                    r=min(r,R);
                    if(l<=r)
                    {
                        add(l,+1);
                        if(r+1<=R) add(r+1,-1);
                    }
                }
                ll pos=ri;
                if(L<=pos&&pos<=R)
                {
                    add(pos,-1);
                    if(pos+1<=R) add(pos+1,+1);
                }
            }
        }
        for(ll i=1;i<=m;i++)
        {
            if(c[i]>0)
            {
                ll ci=c1[i],Ci=c[i];
                for(ll k=0;k<30;++k)
                {
                    if((Ci>>k)&1) continue;
                    ll mask_high=(((1LL<<30)-1))^((1LL<<(k+1))-1),base_high=(ci^Ci)&mask_high,bit_k=((ci^Ci)>>k)&1,t_bit=bit_k^1,base=base_high|(t_bit<<k),l=base,r=base+(1LL<<k)-1;
                    l=max(l,L);
                    r=min(r,R);
                    if(l<=r)
                    {
                        add(l,+1);
                        if(r+1<=R) add(r+1,-1);
                    }
                }
                ll pos=ci;
                if(L<=pos&&pos<=R)
                {
                    add(pos,-1);
                    if(pos+1<=R) add(pos+1,+1);
                }
            }
        }
        ll cur=0;
        for(ll i=1;i<=n;i++) if(r[i]>0)
        {
            ll x=r1[i]^L;
            if(x>r[i]) cur++;
            if(x==0) cur--;
        }
        for(ll i=1;i<=m;i++) if(c[i]>0)
        {
            ll x=c1[i]^L;
            if(x>c[i]) cur++;
            if(x==0) cur--;
        }
        sort(shijian.begin(),shijian.end());
        ll mymin=cur;
        ll i=0;
        while(i<(ll)shijian.size()&&shijian[i].first==L) i++;
        while(i<(ll)shijian.size())
        {
            ll pos=shijian[i].first;
            while(i<(ll)shijian.size()&&shijian[i].first==pos)
            {
                cur+=shijian[i].second;
                i++;
            }
            mymin=min(mymin,cur);
        }
        
        cout<<sumr+sumc+mymin<<"\n";
    }
    return 0;
}

```
:::

:::info[后言]
`scanf/printf`和`cin/cout`真的不能混用啊，本蒟蒻在赛时被这个玄学问题卡了两个多小时。
:::
