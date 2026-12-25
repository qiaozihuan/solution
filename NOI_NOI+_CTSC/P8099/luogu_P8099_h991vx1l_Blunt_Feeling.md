## P8099 [USACO22JAN] Minimizing Haybales P 题解

既然给了 4s 时限，那就放心想 $\mathcal{O}(n\log^{2}n)$ 的解法。

一个显然的性质是，对于每个数 $a_i$，它的最大活动空间 $[l,r]$ 满足 $\forall j\in [l,r], \lvert a_i-a_j \rvert \le k$。根据贪心的思想，当 $a_i$ 通过交换活动到最小的 $pos$ 前，且 $pos$ 满足 $pos\in [l,i-1],a_{pos}>a_i$ 时一定最优。只考虑往左活动，因为往右不一定更优。

不离散化，直接使用普通的线段数维护区间最小、最大值。从前往后每次新加进来一个 $a_i$，二分一个左端点 $p$，在线段数内查询 $[p,i-1]$ 的最值是否符合条件，找到向左的最大活动空间为 $[p,i-1]$。接着再二分一个最小的 $pos$，找到最小的 $>a_i$ 的位置。如果存在这样的 $pos$，把 $a_i$ 丢到 $pos$ 对应的一个容器里，我使用的是 `multiset`，同时在线段数上更新 $pos$ 所在位置的最小值；否则就把 $a_i$ 作为一个新的值加入线段数。

最后按顺序把每个 `multiset` 里的值取出来即可。总时间复杂度 $\mathcal{O}(n\log^{2}n)$，不开 O2 最慢点 611ms，开 O2 后快到飞起。

### Code
```cpp
#include<bits/stdc++.h>
#define For(i,a,b) for(int i=(a);i<=(b);++i)
#define Rep(i,a,b) for(int i=(a);i>=(b);--i)
using namespace std;
inline int read() {
    char c=getchar();int x=0;bool f=0;
    for(;!isdigit(c);c=getchar())f^=!(c^45);
    for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);
    if(f)x=-x; return x;
}
const int maxn=100050;
int n,m,a[maxn],tree[maxn<<2][2];
void push_up(int rt) {
    tree[rt][0]=min(tree[rt<<1][0],tree[rt<<1|1][0]);
	tree[rt][1]=max(tree[rt<<1][1],tree[rt<<1|1][1]);
}
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
void update(int p,int x0,int x1,int l,int r,int rt)
{
	if(l==r) tree[rt][0]=x0,tree[rt][1]=x1;
	else
	{
		int mid=(l+r)>>1;
		if(p<=mid) update(p,x0,x1,lson);
		else update(p,x0,x1,rson);
		push_up(rt);
	}
}
typedef pair<int,int> P;
P query(int L,int R,int l,int r,int rt)
{
	if(L<=l&&r<=R) return make_pair(tree[rt][0],tree[rt][1]);
	int mid=(l+r)>>1,Max=0,Min=1e9;
	if(L<=mid)
    {
        P ls=query(L,R,lson);
        Max=max(Max,ls.second);
        Min=min(Min,ls.first);
    }
	if(R>mid)
    {
        P rs=query(L,R,rson);
        Max=max(Max,rs.second);
        Min=min(Min,rs.first);
    }
	return make_pair(Min,Max);
}
multiset<int> st[maxn];
int main()
{
    n=read(); m=read();
    a[1]=read();
    update(1,a[1],a[1],1,n,1);
    st[1].insert(a[1]);
    int now=1;
    For(i,2,n)
    {
        a[i]=read();
        int p=now+1,L=1,R=now;
        while(L<=R) //找活动空间为 [p,i-1]
        {
            int mid=L+R>>1;
            P res=query(mid,now,1,n,1);
            if(res.first<a[i]-m||res.second>a[i]+m) L=mid+1;
            else p=min(p,mid),R=mid-1;
        }
        if(p==now+1)
        {
            now++;
            update(now,a[i],a[i],1,n,1);
            st[now].insert(a[i]);
            continue;
        }
        int pos=now+1;
        L=p,R=now;
        while(L<=R) //找最左的 >a[i] 的位置 pos
        {
            int mid=L+R>>1;
            P res=query(p,mid,1,n,1);
            if(res.second>a[i]) pos=min(pos,mid),R=mid-1;
            else L=mid+1;
        }
        if(pos==now+1)
        {
            now++;
            update(now,a[i],a[i],1,n,1);
            st[now].insert(a[i]);
            continue;
        }
        st[pos].insert(a[i]);
        int Min=*st[pos].begin(),Max=*st[pos].rbegin();
        if(a[i]==Min) update(pos,a[i],Max,1,n,1);
    }
    For(i,1,now) for(int x:st[i]) printf("%d\n",x);
    return 0;
}
```
