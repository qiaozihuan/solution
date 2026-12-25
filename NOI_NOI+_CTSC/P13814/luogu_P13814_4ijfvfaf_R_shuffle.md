问题很简单，可以认为是对于一个区间，把区间单独拿出来作为一个序列，记这个序列为 $\{a_i\}$，前缀和序列为 $\{sum_i\}$，就是要求：
$$
\min_{i=1}^{len}\lfloor\frac{sum_i}i\rfloor
$$
考虑把区间塞回原序列，那么就相当于要求：
$$
\min_{i=l}^r\lfloor\frac{sum_i-sum_{l-1}}{i-(l-1)}\rfloor
$$
然后发现这个式子的形式似乎很好的样子。实际上可以直接忽略向下取整，这个并没有什么特殊意义。

那么如果把整个序列视作若干个坐标为 $(i,sum_i)$ 的点，这个问题就是问一个区间到点 $(i,sum_i)$ 的斜率最大值。不难想到凸包。区间问题想到线段树，所以这个问题就变成了一个线段树维护凸包。

时间复杂度为 $O(q\log^2 n)$。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define __MY_TEST__ 0
#define int long long
inline int read()
{
    int re=0,f=1;
    char ch=getchar();
    while(!isdigit(ch)){if(ch=='-') f=-1; ch=getchar();}
    while( isdigit(ch)) re=(re<<3)+(re<<1)+(ch^48),ch=getchar();
    return re*f;
}
const int N=2e5+5;
int sum[N];
vector<int>t[N<<2];
bool check(int x,int y,int z)
{
    return (__int128)(sum[z]-sum[x])*(y-x)<=(__int128)(sum[y]-sum[x])*(z-x);
}
void build(int num,int l,int r)
{
    for(int i=l;i<=r;i++)
    {
        while(t[num].size()>=2&&check(t[num][t[num].size()-2],t[num].back(),i)) t[num].pop_back();
        t[num].push_back(i);
    }
    if(l==r)
    {
        return ;
    }
    int mid=(l+r)>>1;
    build(num*2,l,mid);
    build(num*2+1,mid+1,r);
}
int query(int num,int l,int r,int pl,int pr)
{
    if(l>=pl&&r<=pr)
    {
        int l=1,r=t[num].size()-1,ans=0;
        while(l<=r)
        {
            int mid=(l+r)>>1;
            if(check(pl-1,t[num][mid-1],t[num][mid])) l=mid+1,ans=mid;
            else r=mid-1;
        }
        return t[num][ans];
    }
    int mid=(l+r)>>1;
    if(pl>mid) return query(num*2+1,mid+1,r,pl,pr);
    if(pr<=mid) return query(num*2,l,mid,pl,pr);
    int rl=query(num*2,l,mid,pl,pr),rr=query(num*2+1,mid+1,r,pl,pr);
    return check(pl-1,rl,rr)?rr:rl;
}
signed main(){
#if __MY_TEST__
    freopen(".in","r",stdin);
    freopen(".out","w",stdout);
#endif
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    int n=read(),m=read();
    for(int i=1;i<=n;i++) sum[i]=sum[i-1]+read();
    build(1,1,n);
    while(m--)
    {
        int l=read(),r=l+read()-1;
        int mp=query(1,1,n,l,r);
        if(sum[mp]<sum[l-1]) cout<<"stay with parents\n";
        else cout<<(sum[mp]-sum[l-1])/(mp-l+1)<<'\n';
    }
}

```
