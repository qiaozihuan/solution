## 前言

第二个场切的蓝题，第一个是板子题，不过我感觉这个题挺上位的啊。

## 题目分析

我们考虑对于一个询问 $[l,r]$ 满足什么条件的 $i(l\le i\le r)$ 可以被消灭。显然是 $[l,i-1]$ 中小于 $a_i$ 的数小于 $k$ 个。

由于我们需要统计很多次，我们不妨对每一个 $i$ 求出来最左的一个位置，使得从这个位置开始到 $i$。

由于我们只关心和 $a_i$ 的大小关系，我们可以 $01$ 化，让小的数是 $1$（反过来也可以，这样比较方便）。

由于每次需要修改很多位置，不妨从小到大处理，可以通过单点修改完成。

下一步是求最左位置，显然如果 $[x,i]$ 可行，那 $[x+1,i]$ 也是可行的，满足单调性可以二分。

二分的判断就是 $[x,i]$ 的和是否小于 $k$。

由于需要求和，可以使用线段树、树状数组，显然线段树更适合二分，因为线段树二分可以降低复杂度。

有一个细节就是如果二分 $[x,i],k-1$ 不方便可以转化为 $[x,n],(k-1)+y$，这里 $y$ 表示 $[i+1,n]$ 的和。

我们现在获得了若干个区间 $[lef_i,i]$，考虑怎么统计答案。

对于询问 $(ql,qr)$ 可以贡献给答案的区间有如下要求：
1. $lef_i\le ql$，这是 $lef$ 的定义；
2. $ql\le i\le qr$，不然就不会被统计。

综合一下就是 $lef_i\le ql\le i\le qr$。

考虑按照左端点排序做扫描线（~~其实我是写出来之后才发现这是扫描线的~~），考虑都按左端点排序。

每当 $lef_i$ 的上限增加，就会对应增加 $i$，然后解决问题，这可以用树状数组维护。

时间复杂度 $O((n+q)\log n)$。

## 代码

```cpp
#include<bits/stdc++.h>
#define getchar getchar_unlocked
using namespace std;
constexpr int N=1e6+1;
int n,k,q,a[N],p[N],lef[N],rt,tot,ff[N],ans[N],curp;
__inline void read(int&x){
    x=0;
    char ch=getchar();
    while(!isdigit(ch))
        ch=getchar();
    while(isdigit(ch))
        x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
    return;
}
__inline void add(int x,int k){
	#define lowbit(x) ((x)&(-(x)))
	for(;x<=n;x+=lowbit(x))
		ff[x]+=k;
	return;
	#undef lowbit
}
__inline int qry(int x){
	#define lowbit(x) ((x)&(-(x)))
	int ret=0;
	for(;x;x-=lowbit(x))
		ret+=ff[x];
	return ret;
	#undef lowbit
}
__inline int qry(int l,int r){
    return qry(r)-qry(l-1);
}
struct SegTreeNode{
    int l,r,ls,rs,sum;
    SegTreeNode(int l=0,int r=0):l(l),r(r),ls(0),rs(0),sum(0){}
}f[N<<1];
__inline void pushup(int cur){
    f[cur].sum=f[f[cur].ls].sum+f[f[cur].rs].sum;
    return;
}
inline void build(int l,int r,int&cur){
    f[cur=(++tot)]=SegTreeNode(l,r);
    if(l==r)
        return;
    int mid=(l+r)>>1;
    build(l,mid,f[cur].ls),build(mid+1,r,f[cur].rs);
    return;
}
inline void modify(int pos,int cur){
    if(f[cur].l==f[cur].r){
        f[cur].sum=1;
        return;
    }
    int mid=(f[cur].l+f[cur].r)>>1;
    if(pos<=mid)
        modify(pos,f[cur].ls);
    else
        modify(pos,f[cur].rs);
    return pushup(cur);
}
inline int qsum(int l,int r,int cur){
    if(l<=f[cur].l&&f[cur].r<=r)
        return f[cur].sum;
    int mid=(f[cur].l+f[cur].r)>>1,ret=0;
    if(l<=mid)
        ret+=qsum(l,r,f[cur].ls);
    if(mid<r)
        ret+=qsum(l,r,f[cur].rs);
    return ret;
}
inline int query(int val,int cur){
    if(f[cur].l==f[cur].r)
        return f[cur].sum<=val?f[cur].l:f[cur].l+1;
    if(val<f[f[cur].rs].sum)
        return query(val,f[cur].rs);
    else
        return query(val-f[f[cur].rs].sum,f[cur].ls);
}
vector<int>rightp[N];
tuple<int,int,int>queries[N];
__inline bool cmp(tuple<int,int,int>a,tuple<int,int,int>b){
	return(get<1>(a))<(get<1>(b));
}
int main(){/*
    ios::sync_with_stdio(0);
    cin.tie(nullptr);
    cout.tie(nullptr);*/
    read(n),read(k),read(q);
//    cin>>n>>k>>q;
    for(int i=1;i<=n;i++){
        read(a[i]);
//        cin>>a[i];
        p[a[i]]=i;
    }
    build(1,n,rt);
    for(int i=1;i<=n;i++){
        modify(p[i],1);
        int id=query(k+qsum(p[i],n,1)-1,1);
        lef[p[i]]=id;
    }
    for(int i=1;i<=n;i++)
    	rightp[lef[i]].push_back(i);/*
    for(int i=1;i<=n;i++){
        cout<<lef[i]<<' ';
    }
    cout<<'\n';*/
    for(int i=1,ql,qr;i<=q;i++){
        read(ql),read(qr);
//    	cin>>ql>>qr;
    	queries[i]=make_tuple(i,ql,qr);
	}
	sort(queries+1,queries+q+1,cmp);/*
	for(int i=1;i<=q;i++){
		int id=(get<0>(queries[i])),ql=(get<1>(queries[i])),qr=(get<2>(queries[i]));
		cout<<id<<' '<<ql<<' '<<qr<<'\n';
	}*//*
	for(int i=1;i<=n;i++){
		cout<<i<<' ';
		for(auto val:rightp[i])
			cout<<val<<' ';
		cout<<'\n';
	}*/
	for(int i=1,id,ql,qr;i<=q;i++){
		id=(get<0>(queries[i])),ql=(get<1>(queries[i])),qr=(get<2>(queries[i]));
		while(curp<ql){
			for(auto v:rightp[curp+1])
				add(v,1);
			curp++;
		}/*
		for(int i=1;i<=n;i++){
			cout<<qry(i,i)<<" \n"[i==n];
		}*/
		ans[id]=qry(qr)-qry(ql-1);
	}
	for(int i=1;i<=q;i++)
		cout<<ans[i]<<'\n';
    return 0;
}
```
