# P7707 「Wdsr-2.7」百花齐放的太阳花田
## 前言
这道题的空间限制，是十分令人头痛的一点，如果你也有如此烦恼，不妨看看这篇题解。
## 分析
对于区间颜色段数，这是一个经典问题，对于线段树而言，每个节点维护三个值 $sum,lc,rc$，分别表示这个节点内的颜色段数，左端点的颜色和右端点的颜色。当两个区间合并时，新的颜色段数就是两个区间的颜色段数之和，如果左区间的右端点颜色和右端点的左区间颜色相同，则颜色段数 -1。

对于此题而言，一个问题是，有一些点是不计入贡献的，这一点貌似并不好解决。

所以，既然解决不了，就不解决了，干脆把所有可能都存下来。

那么对于一个线段树节点而言，不仅要存 $sum,lc,rc$，还多一个 $val$ 值，即区间内所有点的权值。记其区间长为 $siz$，对于 $sum,lc,rc,val$,每一个值都要存 $siz$ 种可能。

这看起来空间会炸，但是实际上，会发现每个节点存的值的数量和区间长度有关，而线段树的每一层区间长度为 $n$，而层数只有 $\log(n)$ 层，所以并不会爆。

对于合并，由于每一个区间只会由其两个儿子区间合并一次，而用类似于归并排序的方式合并，时间复杂度同样与区间长度有关，所以建树的时间复杂度是 $n\log(n)$。

但一个问题是，对于新加入的节点，无法提前预处理，一个想法是提前就将线段树的区间长度设为 $n+m$。

那么每加入一个节点，其所有的祖先都要合并一次吗？那时间复杂度不就炸了。但是，我们发现，对于一个还没有被后来加入的数填满的区间，再查询时是不会查到这个节点的，所以可以让这些区间也仅仅在被填满时合并一次，那么时间就也不会爆了。均摊下来，每一次插入节点的时间复杂度为 $\log(n)$。

对于查询，我们已知会有 $\log(n)$ 个线段树上的节点做贡献，而对于一个节点，为了确定是存的哪一个值做贡献，需要二分，所以一次查询的时间复杂度为 $\log^2(n)$。

时间复杂度为 $m\log^2(n)$。

## 关于空间
分享一些我在这道题目上所使用的节省空间的方法。

对于线段树，我们习惯开 4 倍空间，但是线段树的节点通常只有 $2n$ 个，一个办法是，可以找第一个大于 $2n$ 的 2 的整数次幂的值，而如果想要卡的更极端，实际上可以自己写一个 dfs 去跑一便最大的编号是什么。

由于每个节点需要存的值的数量不固定，想到使用 vector，但是如果对于要存的 4 个值，开 4 个 vector，那么相比于将这 4 个值开成一个结构体，而只开 1 个 vector 而言，空间会增加近 200MB !（实测）这是由于 vector 的固定开销太高（具体可以去查询一些资料）。

另外，对于众所周知，vector 的空间要算两倍，这是因为 vector 在申请内存时会多申请一倍，这当然是不好的。考虑到当一个线段树节点合并完成之后，就不再需要动 vector 中值的数量，那么可以使用 .shrink_to_fit() 函数，空间还能再小 30 MB。

最终我的代码仅 212MB。
## 代码
```cpp
#include <bits/stdc++.h>
using namespace std;
int n,m,k,now,ans;
int a[500010],b[500010];
struct sgt
{
	int val,sum,lc,rc;
	sgt(int _val,int _sum,int _lc,int _rc) :
	val(_val),sum(_sum),lc(_lc),rc(_rc){}
	sgt(){}
};
vector<sgt>t[2097200];
void merge(int rt,int ls,int rs)
{
	int len1=t[ls].size(),len2=t[rs].size();
	int i=0,j=0;
	while(i<len1&&j<len2)
	{
		if(t[ls][i].val<t[rs][j].val)
		{
			if(j) t[rt].emplace_back(t[ls][i].val,t[ls][i].sum+t[rs][j-1].sum-(t[ls][i].rc==t[rs][j-1].lc),t[ls][i].lc,t[rs][j-1].rc);
			else t[rt].emplace_back(t[ls][i].val,t[ls][i].sum,t[ls][i].lc,t[ls][i].rc);
			i++;
		}
		else
		{
			if(i) t[rt].emplace_back(t[rs][j].val,t[ls][i-1].sum+t[rs][j].sum-(t[ls][i-1].rc==t[rs][j].lc),t[ls][i-1].lc,t[rs][j].rc);
			else t[rt].emplace_back(t[rs][j].val,t[rs][j].sum,t[rs][j].lc,t[rs][j].rc);
			j++;
		}
	}
	for(;i<len1;i++) t[rt].emplace_back(t[ls][i].val,t[ls][i].sum+t[rs][j-1].sum-(t[ls][i].rc==t[rs][j-1].lc),t[ls][i].lc,t[rs][j-1].rc);
	for(;j<len2;j++) t[rt].emplace_back(t[rs][j].val,t[ls][i-1].sum+t[rs][j].sum-(t[ls][i-1].rc==t[rs][j].lc),t[ls][i-1].lc,t[rs][j].rc);
	t[rt].shrink_to_fit();
}
void build(int rt,int l,int r)
{
	if(l>n) return;
	if(l==r)
	{
		t[rt].emplace_back(a[l],1,b[l],b[l]);
		t[rt].shrink_to_fit();
		return;
	}
	int mid=(l+r)>>1,ls=rt<<1,rs=rt<<1|1;
	build(ls,l,mid); build(rs,mid+1,r);
	if(r<=n) merge(rt,ls,rs);
}
struct ANS
{
	int Sum,Lc,Rc;
	ANS(int _Sum,int _Lc,int _Rc) :
	Sum(_Sum),Lc(_Lc),Rc(_Rc){}
	ANS(){}
};
ANS operator+(const ANS& s1,const ANS& s2)
{
	if(!s1.Sum) return s2;
	if(!s2.Sum) return s1;
	ANS res;
	res.Sum=s1.Sum+s2.Sum-(s1.Rc==s2.Lc);
	res.Lc=s1.Lc;
	res.Rc=s2.Rc;
	return res;
}
ANS query(int rt,int l,int r,int pl,int pr,int x)
{
	if(l>=pl&&r<=pr)
	{
		int pos=upper_bound(t[rt].begin(),t[rt].end(),x,[](int v,const sgt& s){return v<s.val;})-t[rt].begin();
		if(pos) return ANS(t[rt][pos-1].sum,t[rt][pos-1].lc,t[rt][pos-1].rc);
		else return ANS(0,0,0);
	}
	int mid=(l+r)>>1,ls=rt<<1,rs=rt<<1|1;
	if(pl<=mid)
	{
		if(pr>mid) return query(ls,l,mid,pl,pr,x)+query(rs,mid+1,r,pl,pr,x);
		else return query(ls,l,mid,pl,pr,x);
	}
	else return query(rs,mid+1,r,pl,pr,x);
}
void insert(int rt,int l,int r,int pos,int x,int y)
{
	if(l==r)
	{
		t[rt].emplace_back(x,1,y,y);
		t[rt].shrink_to_fit();
		return;
	}
	int mid=(l+r)>>1,ls=rt<<1,rs=rt<<1|1;
	if(pos<=mid) insert(ls,l,mid,pos,x,y);
	else insert(rs,mid+1,r,pos,x,y);
	if(r==now) merge(rt,ls,rs);
}
int main()
{
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=n;i++) cin>>b[i];
	build(1,1,n+m);
	now=n;
	for(int mm=1;mm<=m;mm++)
	{
		int op,l,r,x,y; cin>>op;
		if(op==1)
		{
			cin>>l>>r>>x;
			l^=ans*k; r^=ans*k; x^=ans*k;
			ans=query(1,1,n+m,l,r,x).Sum;
			cout<<ans<<'\n';
		}
		else
		{
			cin>>x>>y;
			x^=ans*k; y^=ans*k;
			++now;
			insert(1,1,n+m,now,x,y);
		}
	}
	return 0;
}
```
