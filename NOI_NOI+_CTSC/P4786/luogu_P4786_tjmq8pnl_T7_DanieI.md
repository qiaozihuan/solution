神秘多测，大致是 $\log n$ 的单次查询，所以这个题大概率不是字符串题，而 $\log n$ 启示我们去往数据结构方面想。

进行几个比较常见的转化：将 `C` 设为 $1$，`T` 为 $-1$，那么题目给的“其 `C` 的数量都不小于 `T` 的数量”就可以转化为**区间和大于等于 $0$**。

于是我们有了一个很简单的贪心：从左到右扫一遍字符串，如果前缀小于 $0$，删掉当前位置。同理再从后往前扫一遍。

考虑优化，显然需要从**区间和大于等于 $0$** 这个限制入手，我们该怎么用呢？

回想起**允许不选的**最大子段和存在很优秀的性质：其任意的前后缀和一定大于等于 $0$。

所以我们不会删除最大子段和中的点。

那么，我们就只需要满足外面的限制。

设最大子段和为 $M$，查询的区间和为 $S$，那么剩下的部分就是 $S-M$，需要删除的就是 $M-S$ 了。

---

思路很奇特，但是见过一次之后应该就会了。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define ls(p) (p<<1)
#define rs(p) ((p<<1)|1)
#define mid ((l+r)>>1)
using namespace std;

const int N=5e5+5,M=2e6+5;
int a[N];
struct node{int sum,maxn,maxl,maxr;}tr[M];

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

inline node merge(node x,node y){
    node z;
    z.sum=x.sum+y.sum;
    z.maxn=max({x.maxn,y.maxn,x.maxr+y.maxl});
    z.maxl=max(x.maxl,x.sum+y.maxl);
    z.maxr=max(y.maxr,x.maxr+y.sum);
    return z;
}

inline void build(int p,int l,int r){
    if(l==r){//注意可以不选
        if(a[l]==1) tr[p]={1,1,1,1};
        else tr[p]={-1,0,0,0};
        return;
    }
    build(ls(p),l,mid);build(rs(p),mid+1,r);
    tr[p]=merge(tr[ls(p)],tr[rs(p)]);
}

inline node ask(int p,int l,int r,int x,int y){
    if(x<=l && r<=y) return tr[p];
    if(y<=mid) return ask(ls(p),l,mid,x,y);
    if(x>mid) return ask(rs(p),mid+1,r,x,y);
    return merge(ask(ls(p),l,mid,x,y),ask(rs(p),mid+1,r,x,y));
}

signed main(){
    // freopen("election.in","r",stdin);
    // freopen("election.out","w",stdout);
    int n,T;string s;cin>>n>>s>>T;s=" "+s;
    for(int i=1;i<=n;i++) a[i]=(s[i]=='C'?1:-1);
    build(1,1,n);
    while(T--){
        int l=read(),r=read();
        node tmp=ask(1,1,n,l,r);
        cout<<tmp.maxn-tmp.sum<<"\n";
    }
	return 0;
}
```
:::
