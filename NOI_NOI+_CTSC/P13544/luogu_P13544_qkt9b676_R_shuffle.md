考虑 dp。

不难发现状态不好设计。因为总共三行，不可能同时兼顾。所以考虑暂时把第三行舍去，设 $f_i$ 表示到第二行的 $i$ 时再向下走的最小代价，则答案应为 $\min(f_i+\sum\limits_{j=i}^na_{3,j})$。

然后考虑 $f_i$ 的转移，不难想到去枚举在那个位置从第一行进入第二行。但是由于进入第二行有条件，所以不妨先考虑枚举用哪个区间把 $(2,i)$ 这个位置覆盖了。不妨设选的是 $k$ 号区间，则有两种转移，一种是从第二行过来，即 $f_{l_k-1}+\sum\limits_{j=l_k}^ia_{2,j}$，一种是在区间中的某个位置从第一行下来，即 $\min\limits_{j=l_k}^i(\sum\limits_{x=1}^ja_{1,x}+\sum\limits_{x=j}^ia_{2,x})$。且两者都要额外付出 $k_k$ 的代价。

不妨设 $[1,i-1]$ 的 $f$ 都已经转移完了，考虑 $f_i$ 的转移。首先需要知道哪些区间是跨过 $i$ 的，这就是扫描线的经典问题。然后考虑先维护好第一种转移，由于只和选取的区间有关，这个就考虑把扫描线中还存在的区间挂到线段树上，是简单的；第二种转移，由于对于每个位置其除去选取区间会带来的代价是不同的，其余部分是只随位置的改变而改变的。不妨先考虑把其余部分挂上线段树，然后再考虑一个区间会对哪部分造成影响。由于区间 $\max$ 是不好撤销的，所以就考虑把区间的影响挂到单点上，这样问题就变成了找 $v_1(x)+v_2(y),x<y$ 的最大值了，这个也是经典的线段树问题。

至于扫描线中的撤销问题，可以对每个位置额外开一个 ```set``` 来维护。

时间复杂度是 $O((n+q)\log n)$ 的。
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
const int N=5e5+5;
multiset<int>s1[N],s2[N];
int a[3][N],sum[3][N];
vector<int>sadd[N],sdel[N];
int l[N],r[N],v[N];
int f[N];
struct SGT1
{

int t[N<<2];
void build(int num,int l,int r)
{
    t[num]=-1e16;
    if(l==r) return ;
    int mid=(l+r)>>1;
    build(num*2,l,mid);
    build(num*2+1,mid+1,r);
}
void modify(int num,int l,int r,int pos,int x)
{
    if(l==r)
    {
        t[num]=x;
        return ;
    }
    int mid=(l+r)>>1;
    if(pos<=mid) modify(num*2,l,mid,pos,x);
    else modify(num*2+1,mid+1,r,pos,x);
    t[num]=max(t[num*2],t[num*2+1]);
}
int query(int num,int l,int r,int pl,int pr)
{
    if(l>=pl&&r<=pr) return t[num];
    int mid=(l+r)>>1,re=-1e16;
    if(pl<=mid) re=max(re,query(num*2,l,mid,pl,pr));
    if(pr>mid) re=max(re,query(num*2+1,mid+1,r,pl,pr));
    return re;
}

}t1;
struct SGT2
{

array<int,3>t[N<<2];
array<int,3>merge(array<int,3>a,array<int,3>b)
{
    array<int,3>re;
    re[0]=max(a[0],b[0]);
    re[1]=max(a[1],b[1]);
    re[2]=max(max(a[2],b[2]),a[0]+b[1]);
    return re;
}
void build(int num,int l,int r)
{
    if(l==r)
    {
        t[num][0]=-1e16;
        t[num][1]=(l?sum[0][l]-sum[1][l-1]:0);
        t[num][2]=-1e16;
        return ;
    }
    int mid=(l+r)>>1;
    build(num*2,l,mid);
    build(num*2+1,mid+1,r);
    t[num]=merge(t[num*2],t[num*2+1]);
}
void modify(int num,int l,int r,int pos,int x)
{
    if(l==r)
    {
        t[num][0]=x;
        return ;
    }
    int mid=(l+r)>>1;
    if(pos<=mid) modify(num*2,l,mid,pos,x);
    else modify(num*2+1,mid+1,r,pos,x);
    t[num]=merge(t[num*2],t[num*2+1]);
}
array<int,3>query(int num,int l,int r,int pl,int pr)
{
    if(l>=pl&&r<=pr) return t[num];
    int mid=(l+r)>>1;
    if(pr<=mid) return query(num*2,l,mid,pl,pr);
    if(pl>mid) return query(num*2+1,mid+1,r,pl,pr);
    return merge(query(num*2,l,mid,pl,pr),query(num*2+1,mid+1,r,pl,pr));
}

}t2;
signed main(){
#if __MY_TEST__
    freopen("business.in","r",stdin);
    freopen("business.out","w",stdout);
#endif
    int n=read(),q=read();
    for(int tp=0;tp<3;tp++) for(int i=1;i<=n;i++) sum[tp][i]=sum[tp][i-1]+(a[tp][i]=read());
    for(int i=1;i<=q;i++)
    {
        l[i]=read(),r[i]=read(),v[i]=read();
        sadd[l[i]].push_back(i);
        sdel[r[i]+1].push_back(i);
    }
    t1.build(1,0,n);t2.build(1,0,n);
    f[0]=-1e16;
    for(int i=0;i<=n;i++) s1[i].insert(-1e16),s2[i].insert(-1e16);
    for(int i=1;i<=n;i++)
    {
        for(auto x:sadd[i])
        {
            s1[i-1].insert(f[i-1]-sum[1][i-1]-v[x]);
            s2[i-1].insert(-v[x]);
            t1.modify(1,0,n,i-1,*prev(s1[i-1].end()));
            t2.modify(1,0,n,i-1,*prev(s2[i-1].end()));
        }
        for(auto x:sdel[i])
        {
            s1[l[x]-1].erase(s1[l[x]-1].find(f[l[x]-1]-sum[1][l[x]-1]-v[x]));
            s2[l[x]-1].erase(s2[l[x]-1].find(-v[x]));
            t1.modify(1,0,n,l[x]-1,*prev(s1[l[x]-1].end()));
            t2.modify(1,0,n,l[x]-1,*prev(s2[l[x]-1].end()));
        }
        int tmp1=t1.query(1,0,n,0,i-1),tmp2=t2.query(1,0,n,0,i)[2];
        f[i]=max(tmp1,tmp2)+sum[1][i];
    }
    int ans=-1e16;
    for(int i=1;i<=n;i++) ans=max(ans,f[i]+sum[2][n]-sum[2][i-1]);
    cout<<ans<<'\n';
}
```
