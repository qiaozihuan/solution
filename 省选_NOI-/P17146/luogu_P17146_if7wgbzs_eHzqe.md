# 题意

求 $q$ 个给定区间中任意数异或和与 $K$ 按位或的最大值。

# Solution

看到是选任意多个数异或，很自然的想到线性基。那怎么处理区间查询呢，我们可以考虑对于每个 $i\in [1,n]$，维护一个以 $i$ 结尾的前缀线性基，那怎么处理左端点呢，有一个非常经典的做法，可以对于每个基向量额外记录其位置信息 $pos$，然后插入时贪心地插入。\
记当前插入数位 $v$，其为第 $p$ 个数，从高位往低位扫。

- 若当前位为 $0$，跳过。
- 若当前位还没有基，则将当前 $v$ 设为基。
- 若当前位已有基，且其 $pos < p$，则交换 $v$ 和当前位置上的基，并继续往下扫。

在这题中，因为是要与 $K$ 按位或，无论如何 $K$ 中原是 $1$ 的位最终都还是 $1$，对最大化没有贡献，那么我们可以在开始时便将 $K$ 中 $1$ 的位置零，避免它占用一个数，然后贪心求答案时我们只要判断当前位置在不在范围内即可。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;
const int N=1e4+7,LOG=29;
int T,n,q,k;
struct Linearbasis
{
    int val[LOG+1],pos[LOG+1];
    void insert(int x,int p)
    {
        for(int i=LOG;i>=0;i--)
        {
            if(!((x>>i)&1)) continue;
            if(!val[i]) { val[i]=x; pos[i]=p; return; }
            if(pos[i]<p) swap(val[i],x),swap(pos[i],p);
            x^=val[i];
        }
    }
    int query_max(int res,int l)
    {
        for(int i=LOG;i>=0;i--) if(pos[i]>=l) res=max(res,res^val[i]);
        return res;
    }
}a[N];
void solve()
{
    cin >> n >> q >> k;
    int tmp=~k;
    int i,j,v,l,r;
    for(i=1;i<=n;i++) cin >> v,v&=tmp,a[i]=a[i-1],a[i].insert(v,i);
    while(q--)
    {
        cin >> l >> r;
        cout << a[r].query_max(k,l) << '\n';
    }
}
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0); cout.tie(0);
    cin >> T;
    while(T--) solve();
    return 0;
}
```
