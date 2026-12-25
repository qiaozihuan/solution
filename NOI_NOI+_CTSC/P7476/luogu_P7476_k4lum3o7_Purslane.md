# Solution

这几天感觉魂不守舍，一直想不出失去了什么。

然后发现三天没写题解了！所以来写一篇。

本题用大量的**区间修改**以及集合最大值操作。因此考虑使用线段树 + 平衡树实现。

我们建立一个线段树，线段树每个节点上维护**所有完全覆盖这个区间的操作 $1$ 的 $k$ 构成的集合**，并且维护其所有子孙节点的**集合**中所有数的最大值。

对于操作 $1$，我们只需要和普通的线段树操作一样。

对于操作 $2$，我们也和普通的查询一样，不过一路中访问的节点的最大值都要加入答案。因为它们都可以完全覆盖访问区间。在你的访问区间完全覆盖当前区间而退回的时候不要忘记加上这个区间子孙结点的最大值。

对于操作 $3$，我们首先用操作 $2$ 求出最大值 $mx$。然后考虑把最大值删去。在我们访问的每个区间里面，分情况讨论。

- 如果当前区间的最大值和所有子孙的最大值都要小于 $mx$，显然删不掉，回去。
- 如果当前区间完全覆盖我们要删除的区间。如果当前区间的最大值等于 $mx$，那么我们考虑把这个 $mx$ 删掉。不过你发现，还有一些不在我们要删去区间的位置被删去了，因此我们需要用操作 $1$ 补救。否则，我们往左右两个区间递归。
- 如果当前区间被我么要删除的区间覆盖。如果当前区间的最大值等于 $mx$，直接删掉啥事没有。否则，还是往左右递归。

感觉这个复杂度极其逆天。前两个操作都是 $O(\log^2 n)$ 的树套树基本操作，我们看看第三种操作。我们发现，补救操作 $1$ 最多发生 $O(1)$ 次（换句话说，删除区间左侧的补救和右侧的补救最多各发生一次）。而对于已经被删除区间完全覆盖还往下递归的情况，可以使用势能分析法。你一次操作最多插入 $O(n \log n)$ 个数，而你为了删掉一个数，最多要暴力下传 $O(\log n)$ 次，而每次其实都是 $O(1)$ 的。

所以总的复杂度就是 $O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=4e5+10;
int n,m,mx[MAXN<<2];
multiset<int> st[MAXN<<2];
#define lson (k<<1)
#define rson (k<<1|1)
#define mid (l+r>>1)
int calc(int k) {
	if(st[k].size()==0) return -1;
	return *(--st[k].end());
}
void insert(int k,int l,int r,int x,int y,int v) {
	if(x<=l&&r<=y) return st[k].insert(v),mx[k]=max(mx[k],v),void();
	if(x<=mid) insert(lson,l,mid,x,y,v);
	if(y>mid) insert(rson,mid+1,r,x,y,v);
	mx[k]=max({mx[lson],mx[rson],calc(k)});
	return ;
}
void del(int k,int l,int r,int x,int y,int v) {
	if(mx[k]<v) return ;
	if(calc(k)==v) {
		st[k].erase(st[k].find(v));
		if(l<x) insert(k,l,r,l,x-1,v);
		if(y<r) insert(k,l,r,y+1,r,v);
		mx[k]=max({mx[lson],mx[rson],calc(k)});
		return ;	
	}
	if(x<=mid) del(lson,l,mid,x,y,v);
	if(y>mid) del(rson,mid+1,r,x,y,v);
	mx[k]=max({mx[lson],mx[rson],calc(k)});
	return ;
}
int query(int k,int l,int r,int x,int y) {
	int ans=calc(k);
	if(x<=l&&r<=y) return max(ans,mx[k]);
	if(y<=mid) return max(ans,query(lson,l,mid,x,y));
	if(x>mid) return max(ans,query(rson,mid+1,r,x,y));
	return max({ans,query(lson,l,mid,x,y),query(rson,mid+1,r,x,y)});
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	memset(mx,-1,sizeof(mx));
	cin>>n>>m;
	ffor(i,1,m) {
		int op,l,r,v;
		cin>>op>>l>>r;
		if(op==1) cin>>v,insert(1,1,n,l,r,v);	
		if(op==3) {
			v=query(1,1,n,l,r);
			cout<<v<<'\n';
		}
		if(op==2) {
			v=query(1,1,n,l,r);
			if(v!=-1) del(1,1,n,l,r,v);	
		}
	}
	return 0;
}
```
