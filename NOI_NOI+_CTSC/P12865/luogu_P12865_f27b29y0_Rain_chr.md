本来以为是很有新意的题，结果发现题解里面都用了同一个关于冒泡排序的套路，瞬间感觉自己唐完了。

首先不难想到将区间拆成 $[1,r]$ 和 $[1,l-1]$，于是每次询问只需要求前缀和。

观察可以得到一个数 $a_i$ 的移动轨迹可以分为两个阶段：

1. $a_i$ 不是前缀最大值

    设 $a_i$ 前面恰好有 $d$ 个严格大于 $a_i$ 的数，那么在最开始的 $d$ 轮冒泡排序中 $a_i$ 下标每次减 1
   
2. $a_i$ 是前缀最大值

    每次 $a_i$ 的下标变成下一个前缀最大值的下标减 $1$

由于移动方式不同，于是我们将前缀最大值和非前缀最大值分开维护。

首先来看 $a_i$ 不是前缀最大值的情况，用 BIT 求出 $d$ 即可得到其成为前缀最大值的时刻，也就是进入阶段 2 的时刻。

在阶段一中，如果已经进行了 $k$ 轮冒泡排序，显而易见其下标就应该为 $i-k$。所以如果其在前缀 $[1,r]$ 中，那么就会有 $i\le k+r$，这个可以用 BIT 方便地统计。

其次来看 $a_i$ 是前缀最大值的情况，可以发现每次冒泡排序都是类似循环移位的过程。虽然循环移位我们不好同时维护下标和值，但是考虑到**前缀最大值是单调递增的**，所以我们只需要维护值的集合以及前缀最大值的位置即可，查询 $[1,r]$ 的前缀最大值时，假设其中有 $x$ 个前缀最大值，那么和就对应的所有值中的前 $x$ 小之和。

而前缀最大值的位置是容易维护的，每次冒泡排序只需要将最小的位置变成 $n+2$，然后全局减 1 即可，直接用带标记的 BIT 维护。

对于所有前缀最大值的取值，需要支持的操作仅仅是查询前 $k$ 小，于是拿一颗值域线段树维护即可。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+10;
int a[N];
vector<int> upd[N];
int tot;
int n,q;
struct BIT
{
    int c[2*N];
    int lowbit(int x){return x&-x;}
    void add(int x,int v){while(x<=2*n){c[x]+=v,x+=lowbit(x);}}
    int query(int x){int ans=0;while(x){ans+=c[x],x-=lowbit(x);}return ans;}
}T;
struct node
{
    priority_queue<int,vector<int>,greater<int> > q;
    BIT T;
    int del;
    void push(int x){q.push(x+del),T.add(x+del,1);}
    void pop(){T.add(q.top(),-1),q.pop();}
    int query(int x){return T.query(x+del);}
}S;
struct Seg
{
    int t[N<<5],tot[N<<5],lt[N<<5],rt[N<<5],cnt,root;
    void upd(int &x,int l,int r,int pos)
    {
        if(!x) x=++cnt;
        t[x]+=pos,tot[x]++;
        if(l==r) return ;
        int mid=(l+r)>>1;
        if(pos<=mid) upd(lt[x],l,mid,pos);
        else upd(rt[x],mid+1,r,pos);
    }
    int query(int x,int l,int r,int k)
    {
        if(!x) return 0;
        if(l==r) return min(tot[x],k)*l;
        else
        {
            int mid=(l+r)>>1;
            if(tot[lt[x]]>=k) return query(lt[x],l,mid,k);
            else return t[lt[x]]+query(rt[x],mid+1,r,k-tot[lt[x]]);
        }
    }
    int query(int x,int l,int r,int L,int R)
    {
        if(!x) return 0;
        if(L<=l&&r<=R) return tot[x];
        else
        {
            int mid=(l+r)>>1,k=0;
            if(L<=mid) k+=query(lt[x],l,mid,L,R);
            if(mid+1<=R) k+=query(rt[x],mid+1,r,L,R);
            return k;
        }
    }
}H,C;
int work(int x)
{
    int sum=H.query(H.root,1,1e9,S.query(x));
    // cout<<sum<<'\n';
    sum+=T.query(x+tot);
    return sum;
}
signed main()
{
    // freopen("01-02.in","r",stdin);
    // freopen("1.out","w",stdout);
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i];
    S.push(n+1),H.upd(H.root,1,1e9,1e9);
    for(int i=1;i<=n;i++)
    {
        int cnt=C.query(C.root,1,1e9,a[i]+1,1e9);
        C.upd(C.root,1,1e9,a[i]);
        if(cnt) T.add(i,a[i]),upd[cnt].push_back(i);
        else S.push(i),H.upd(H.root,1,1e9,a[i]);
    }
    // return 0;
    cin>>q;
    while(q--)
    {
        int op,l,r;
        cin>>op;
        if(op==1)
        {
            if(tot==n) continue;
            S.pop(),S.push(n+2),S.del++;
            tot++;
            for(int i:upd[tot]) T.add(i,-a[i]),S.push(i-tot),H.upd(H.root,1,1e9,a[i]);
        }
        else
        {
            cin>>l>>r;
            cout<<work(r)-work(l-1)<<'\n';
        }
    }
    return 0;
}
```
