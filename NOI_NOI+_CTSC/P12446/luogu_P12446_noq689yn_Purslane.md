# Solution

交互题真下头。

考虑建出笛卡尔树。显然查询的时候我们会找到 $l$ 和 $r$ 的 $\rm LCA$，然后询问两边的“单调栈”中最靠外的两个元素的相对大小关系。如图所示：

![](https://s21.ax1x.com/2025/05/13/pEXzs81.png)

如果能建出笛卡尔树，我们就可以归并求出他们的相对大小关系。而归并所用操作次数一定小于等于 $2n$（原因是，每比较一次一定会决策一个位置。而一个位置只会被决策 $2$ 次，分别是其左右第一个比他大的数处）。

那怎么建笛卡尔树呢。发现我们能用 $\log n$ 次询问得出最大值和次大值的位置。知道最大值之后可以直接递归求解。每次求解的问题形如：建立区间 $[l,r]$ 的笛卡尔树，已经知道 $l-1$ 或者 $r+1$ 大于区间内所有数。

这样询问一下就可以知道区间最大值在哪里。

总的询问次数为 $3n + \log n$，小于题目 $4n$ 的限制。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=610;
int n,q,dep[MAXN],ls[MAXN],rs[MAXN],fa[MAXN];
int query(int l,int r) {
	if(l==r) return -1;
	cout<<"? "<<l<<' '<<r<<endl,cout.flush();
	int pos;
	return cin>>pos,pos;
}

int build(int l,int r,int op) {
	if(l>r) return 0;
	if(l==r) return l;
	int rt;
	if(op==0) rt=query(l,r+1);
	else rt=query(l-1,r);
	ls[rt]=build(l,rt-1,0),rs[rt]=build(rt+1,r,1);
	return rt;	
}
vector<int> chain[MAXN];
void dfs(int u,int f) {
	fa[u]=f,dep[u]=dep[f]+1;
	if(ls[u]) dfs(ls[u],u);
	if(rs[u]) dfs(rs[u],u);
	return ;
}
int lca(int u,int v) {
	while(u!=v) {
		if(dep[u]>dep[v]) u=fa[u];
		else v=fa[v];
	}
	return u;
}
void init(int rt) {
	vector<int> lc,rc;
	int tmp=ls[rt];
	while(tmp) lc.push_back(tmp),tmp=rs[tmp];
	tmp=rs[rt];
	while(tmp) rc.push_back(tmp),tmp=ls[tmp];
	int lpos=0,rpos=0;
	while(lpos<lc.size()&&rpos<rc.size()) {
		if(query(lc[lpos],rc[rpos])==lc[lpos]) chain[rt].push_back(lc[lpos]),lpos++;
		else chain[rt].push_back(rc[rpos]),rpos++;
	}
	while(lpos<lc.size()) chain[rt].push_back(lc[lpos]),lpos++;
	while(rpos<rc.size()) chain[rt].push_back(rc[rpos]),rpos++;
	return ;
}
int main() {
	cin>>n;
	int srt=query(1,n),rt;
	if(query(1,srt)==srt) {
		int lp=1,rp=srt-1;
		while(lp<=rp) {
			int mid=(lp+rp>>1);
			if(query(mid,srt)==srt) rt=mid,lp=mid+1;
			else rp=mid-1;
		}
		rs[rt]=srt;
		ls[rt]=build(1,rt-1,0);
		ls[srt]=build(rt+1,srt-1,0);
		rs[srt]=build(srt+1,n,1);
	}
	else {
		int lp=srt+1,rp=n;
		while(lp<=rp) {
			int mid=(lp+rp>>1);
			if(query(srt,mid)==srt) rt=mid,rp=mid-1;
			else lp=mid+1;
		}
		ls[rt]=srt;
		rs[rt]=build(rt+1,n,1);
		ls[srt]=build(1,srt-1,0);
		rs[srt]=build(srt+1,rt-1,1);
	}
	ffor(i,1,n) init(i);
	cout<<"!"<<endl,cout.flush();
	dfs(rt,0);
	cin>>q;
	ffor(i,1,q) {
		int l,r;
		cin>>l>>r;
		int u=lca(l,r);
		assert(l<=u&&u<=r);
		if(l!=u) for(auto id:chain[u]) if(l<=id&&id<=u) {l=id;break ;}
		if(r!=u) for(auto id:chain[u]) if(u<=id&&id<=r) {r=id;break ;}
		int ans=-1;
		for(auto id:chain[u]) {
			if(id==l) {ans=id;break ;}
			if(id==r) {ans=id;break ;}	
		}
		cout<<ans<<endl,cout.flush();
	}
	return 0;
}
```
