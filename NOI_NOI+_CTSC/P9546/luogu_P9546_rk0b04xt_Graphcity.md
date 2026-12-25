首先考虑 $a_i>0$ 的情况，此时某一个人将某条边的权值变成了 0。问题规约为长度为 $n$ 的链，棋子在链首的方案数。通过分析可以发现，当 $n$ 为奇数时后手必胜，$n$ 为偶数时先手必胜。进一步地，考虑棋子在中间时的情况。此时 $n$ 为偶数时先手必胜，$n$ 为奇数时棋子在偶数位先手必胜。

所以说，如果 $a_i>0$ 且 $n$ 是奇数，先手就可以通过断掉一条边的方式必胜。接下来仅考虑 $n$ 是偶数的情况。注意到此时断边者必败。那么什么时候必须断边呢？我们考虑将所有 $a_i$ 减去 1，此时如果某个人必须要断边，当且仅当原图的相邻两个 $a_i$ 都等于 1，也就是新图的相邻两个 $a_i$ 都等于 0，也就是新图他无法移动。

注意到我们又规约到了原问题。所以当所有 $a_i>0$ 时，我们不断执行所有 $a_i$ 减去 1 的操作，直到最小值被减到 0 为止。此时又变成了链的情况，这是好解决的。

使用线段树可以简单维护。总时间复杂度 $O((n+q)\log n)$。

```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rof(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
const int Maxn=3e5;

int n,m,a[Maxn+5];
struct Data{int mn,len,lk,rk,ans;} t[Maxn*4+5],cur;
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)

inline int Get(int x) {if(x&1) return x/2; else return x;}
inline Data operator+(Data a,Data b)
{
    Data c; c.len=a.len+b.len-1,c.mn=min(a.mn,b.mn);
    if(a.mn==b.mn) c.lk=a.lk,c.rk=b.rk,c.ans=a.ans+b.ans+Get(a.rk+b.lk-1);
    else if(a.mn>b.mn) c.lk=a.len+b.lk-1,c.rk=b.rk,c.ans=b.ans;
    else c.lk=a.lk,c.rk=a.rk+b.len-1,c.ans=a.ans; return c;
}
inline void push_up(int p) {t[p]=t[ls(p)]+t[rs(p)];}
inline void Build(int l,int r,int p)
{
    if(l==r) {t[p]=Data{a[l],2,1,1,0}; return;}
    int mid=(l+r)>>1; Build(l,mid,ls(p)),Build(mid+1,r,rs(p)),push_up(p);
}
inline void Modify(int l,int r,int p,int pos,int k)
{
    if(l==r) {t[p]=Data{k,2,1,1,0}; return;}
    int mid=(l+r)>>1;
    if(pos<=mid) Modify(l,mid,ls(p),pos,k);
    else Modify(mid+1,r,rs(p),pos,k);
    push_up(p);
}
inline void Count(int nl,int nr,int l,int r,int p)
{
    if(l<=nl && nr<=r) {if(cur.len==0) cur=t[p]; else cur=cur+t[p]; return;}
    int mid=(nl+nr)>>1;
    if(l<=mid) Count(nl,mid,l,r,ls(p));
    if(r>mid) Count(mid+1,nr,l,r,rs(p));
}

int main()
{
    cin>>n>>m;
    For(i,1,n) cin>>a[i];
    Build(1,n,1);
    while(m--)
    {
        int op,x,y; cin>>op>>x>>y;
        if(op==1) Modify(1,n,1,x,y);
        else
        {
            cur.len=0; Count(1,n,x,y,1);
            if(cur.mn>0 && (y-x+1)&1) printf("%d\n",y-x+1);
            else
            {
                int ans=cur.ans+Get(cur.lk+cur.rk-1);
                printf("%d\n",ans);
            }
        }
    }
    return 0;
}
```
