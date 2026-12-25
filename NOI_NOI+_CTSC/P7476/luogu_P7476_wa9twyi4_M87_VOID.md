**前情提要：**[更好的阅读体验。](https://www.luogu.com.cn/article/wa9twyi4)

## 题目大意

[题目](https://www.luogu.com.cn/problem/P7476)需要维护 $n$ 个可重集合，初始为空，有 $m$ 次操作：

1. 区间 $[ l , r ]$ 的集合中都插入 $k$。

3. 设 $T$ 为区间 $l \sim r$ 的集合的并集中最大的数，则对于所有 $k \in [ l , r ]$，若集合 $k$ 中存在数 $T$，则在集合 $k$ 中删除恰好一个 $T$。

3. 设 $T$ 为区间 $l \sim r$ 的集合的并集中最大的数，查询 $T$，若并集为空输出 $-1$ 。

## 题目分析

看到集合想到什么，线段树啊，线段树维护什么呢？经过分析我们发现我们需要多次插入删除并且查询区间最大值，则考虑用线段树的每个节点都维护一个大根堆，也就是直接使用一个 `priority_queue`，然后就可以使用标记永久化维护了。

之后我们只需要再维护一个区间最大值就可以 $O ( \log  n )$ 查询 $T$ 了，然后堆的最大值也可以以相同时间复杂度维护。

然后你一看，诶，这个删除操作应该怎么办呢，如果是单点删除很显然嘛直接用线段树找到标记然后暴力移除标记就可以了。但如果扩展到区间删除呢？最神奇的地方来了，我们还是可以暴力查询线段树区间最大值后移除标记。

照正常情况来说已经 T 得死死的了啊，但是这道题有一个特点：**集合初始为空**。

这个东西有什么特点呢，我们发现因为你插入之后才会有删除。所以我们如果发现区间最大值已经小于了我们要删除的值，直接剪枝掉就完事，否则代表我们要删除的值就在当前区间中，我们直接暴力删除标记就可以了。

::::info[时间复杂度证明]

我们分析一下发现，因为我们剪枝除去了操作无关的部分，所以我们最多只用删除线段树中每次插入后带来的新元素，也就是我们的插入、查询复杂度均摊下来就是 $O (n \log n)$，而删除的复杂度均摊显然为 $O ( m \log ^ 2 n )$，总时间复杂度 $O ( ( n + m ) \log ^ 2 n)$，足以通过本题。

::::

事实证明，只要敢写都可以成功。

## AC code

```cpp lines=59-61
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2e5+4;
ll n,m;
struct Segment_Tree{
	ll l,r,ans;
	priority_queue<ll> q;
}tree[N<<2];
void add_tag(ll p,ll k){
	tree[p].q.push(k);
	tree[p].ans=max(tree[p].ans,k);
}
void push_up(ll p){
	tree[p].ans=max(max(tree[p<<1].ans,tree[p<<1|1].ans),tree[p].q.top());
}
void push_down(ll p,ll ql,ll qr,ll k){
	if(ql<=tree[p].l&&tree[p].r<=qr){
		return;
	}
	ll mid=(tree[p].l+tree[p].r)>>1;
	if(ql>mid){
		add_tag(p<<1,k);
		push_down(p<<1|1,ql,qr,k);
	}else if(qr<=mid){
		push_down(p<<1,ql,qr,k);
		add_tag(p<<1|1,k);
	}else{
		push_down(p<<1,ql,qr,k);
		push_down(p<<1|1,ql,qr,k);
	}
	push_up(p);
}
void Build_Tree(ll p,ll l,ll r){
	tree[p]=((Segment_Tree){l,r,-1});
	tree[p].q.push(-1);
	if(l==r){
		return;
	}
	ll mid=(l+r)>>1;
	Build_Tree(p<<1,l,mid);
	Build_Tree(p<<1|1,mid+1,r);
}
void update1(ll p,ll ql,ll qr,ll k){
	if(ql<=tree[p].l&&tree[p].r<=qr){
		add_tag(p,k);
		return;
	}
	ll mid=(tree[p].l+tree[p].r)>>1;
	if(ql<=mid){
		update1(p<<1,ql,qr,k);
	}
	if(qr>mid){
		update1(p<<1|1,ql,qr,k);
	}
	push_up(p);
}
void update2(ll p,ll ql,ll qr,ll k){
	if(ql<=tree[p].l&&tree[p].r<=qr&&tree[p].ans<k){
		return; //关键剪枝部分
	}
	if(tree[p].q.top()==k){
		tree[p].q.pop();
		push_down(p,ql,qr,k);
		if(tree[p].l==tree[p].r){
			tree[p].ans=tree[p].q.top();
		}else{
			push_up(p);
		}
		return;
	}
	ll mid=(tree[p].l+tree[p].r)>>1;
	if(ql<=mid){
		update2(p<<1,ql,qr,k);
	}
	if(qr>mid){
		update2(p<<1|1,ql,qr,k);
	}
	push_up(p);
}
ll query(ll p,ll ql,ll qr){
	if(ql<=tree[p].l&&tree[p].r<=qr){
		return tree[p].ans;
	}
	ll mid=(tree[p].l+tree[p].r)>>1;
	ll maxn=tree[p].q.top();
	if(ql<=mid){
		maxn=max(maxn,query(p<<1,ql,qr));
	}
	if(qr>mid){
		maxn=max(maxn,query(p<<1|1,ql,qr));
	}
	return maxn;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	tree[0].q.push(-1);
	tree[0].ans=-1;
	Build_Tree(1,1,n);
	for(int i=1;i<=m;i++){
		ll op,l,r;
		cin>>op>>l>>r;
		if(op==1){
			ll k;
			cin>>k;
			update1(1,l,r,k);
		}else if(op==2){
			ll t=query(1,l,r);
			if(t!=-1){
				update2(1,l,r,t);
			}
		}else{
			cout<<query(1,l,r)<<'\n';
		}
	}
	return 0;
}
```
