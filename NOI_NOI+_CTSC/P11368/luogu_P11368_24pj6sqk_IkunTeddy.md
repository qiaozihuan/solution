# 前言
调了 $4$ 个小时，写篇题解纪念一下。

# 题目分析

对于题型的转化其他题解已经很清楚了，我就简单带过。

### Step 1
令 $s_{t,i}$ 表示在第 $t$ 时刻时，序列上第 $i$ 个的值。又令 $p_{t,i}=\max\limits_{j=1}^{i}s_{t,j}$。则 $ans=\sum\limits_{i=1}^{t}\sum\limits_{j=1}^{x}p_{i,j}$。

这个式子朴素求是 $O(n^2)$ 的，考虑正难则反。正面我们是对于时间扫描线维护下标；反面就考虑枚举下标维护时间。

考虑一个修改 $(x,k)$ 对于答案的影响，就是会对于时间处于当前 $t$ 到 $x$ 下一次修改的 $t'$ 之间，下标大于 $x$ 的值进行一次 check max 操作。查询又需要前面下标的答案。所以需要维护一个历史版本和。

综上考虑吉司机线段树维护历史版本和即可。

### Step 2
吉司机的操作本质就是区间加。

现在就考虑如何维护区间加历史版本和，这里用的辅助数组法。

令 $a_i$ 为原序列，$his_i$ 为 $i$ 位置的历史版本和，再令 $c_i=his_i-t\times a_i$。

最后用 $a$ 和 $c$ 还原 $his$ 即可。

考虑加操作对于 $a$ 和 $c$ 的影响，设当前操作为 $[l,r]$ 加上 $k$。

对于 $i \notin [l,r],a'_i=a_i\space ,\space c'_i=(his_i+a_i)-(t+1)\times a_i=c_i$。

对于 $i\in [l,r],a'_i=a_i+k\space,\space c'_i=(his_i+a_i+k)-(t+1)\times (a_i+k)=c_i-t\times k$。

到此我们就可以直接分开维护 $a$ 和 $c$ 即可。

# Code
```cpp

#include<bits/stdc++.h>
#define ll long long
using namespace std;
//
const int maxn=1e6+10;
const int INF=0x3f3f3f3f;
int n,q,t;
ll ans[maxn];
struct Operation{
	int t,k;
};
vector<Operation>opt[maxn];
struct node{
	int ls,rs;
	int mn,cnt;
	int secmn;
	int tag;
	ll sa,sc;
	ll taga,tagc;
}tree[maxn*2];
int rt,nodecnt;
int build(int l,int r){
	int v=++nodecnt;
	tree[v].mn=0,tree[v].cnt=r-l+1;
	tree[v].secmn=INF;
	tree[v].sa=tree[v].sc=0;
	tree[v].tag=tree[v].taga=tree[v].tagc=0;
	if(l==r)return v;
	int mid=(l+r)>>1;
	tree[v].ls=build(l,mid);
	tree[v].rs=build(mid+1,r);
	return v;
}
void pushup(int v){
	tree[v].sa=tree[tree[v].ls].sa+tree[tree[v].rs].sa;
	tree[v].sc=tree[tree[v].ls].sc+tree[tree[v].rs].sc;
	if(tree[tree[v].ls].mn==tree[tree[v].rs].mn){
		tree[v].mn=tree[tree[v].ls].mn;
		tree[v].cnt=tree[tree[v].ls].cnt+tree[tree[v].rs].cnt;
		tree[v].secmn=min(tree[tree[v].ls].secmn,tree[tree[v].rs].secmn);
	}else if(tree[tree[v].ls].mn<tree[tree[v].rs].mn){
		tree[v].mn=tree[tree[v].ls].mn;
		tree[v].cnt=tree[tree[v].ls].cnt;
		tree[v].secmn=min(tree[tree[v].ls].secmn,tree[tree[v].rs].mn);
	}else{
		tree[v].mn=tree[tree[v].rs].mn;
		tree[v].cnt=tree[tree[v].rs].cnt;
		tree[v].secmn=min(tree[tree[v].rs].secmn,tree[tree[v].ls].mn);
	}
}
void chkmax(int v,int k,ll ka,ll kc){
	if(tree[v].mn>=k)return ;
	tree[v].sa+=ka*tree[v].cnt;
	tree[v].sc-=kc*tree[v].cnt;
	tree[v].taga+=ka;
	tree[v].tagc+=kc;
	tree[v].mn=k;
	tree[v].tag=k;
}
void pushdown(int v){
	if(!tree[v].tag)return ;
	chkmax(tree[v].ls,tree[v].tag,tree[v].taga,tree[v].tagc);
	chkmax(tree[v].rs,tree[v].tag,tree[v].taga,tree[v].tagc);
	tree[v].tag=tree[v].taga=tree[v].tagc=0;
}
void update(int v,int l,int r,int L,int R,int k){
	if(l>=L&&r<=R){
		if(tree[v].mn>=k)return ;
		if(tree[v].secmn>k){
			chkmax(v,k,1ll*(k-tree[v].mn),1ll*(k-tree[v].mn)*t);
			return ;
		}
	}
	pushdown(v);
	int mid=(l+r)>>1;
	if(L<=mid)update(tree[v].ls,l,mid,L,R,k);
	if(R>mid)update(tree[v].rs,mid+1,r,L,R,k);
	pushup(v);
}
ll ask(int v,int l,int r,int L,int R){
	if(l>=L&&r<=R)return tree[v].sc+tree[v].sa*(t+1);
	pushdown(v);
	int mid=(l+r)>>1;
	ll res=0;
	if(L<=mid)res+=ask(tree[v].ls,l,mid,L,R);
	if(R>mid)res+=ask(tree[v].rs,mid+1,r,L,R);
	return res;
}
signed main(){
	cin>>n>>q;
	for(int i=1;i<=q;i++){
		int x,k;
		cin>>x>>k;
		opt[x].push_back({i,k});
	}
	rt=build(1,q);
	for(int i=1;i<=n;i++){
		t=i;
		for(int p=0;p<opt[i].size();p++){
			if(p==opt[i].size()-1)update(rt,1,q,opt[i][p].t,q,opt[i][p].k);
			else update(rt,1,q,opt[i][p].t,opt[i][p+1].t-1,opt[i][p].k);
			ans[opt[i][p].t]=ask(rt,1,q,1,opt[i][p].t);
		}
	}
	for(int i=1;i<=q;i++)cout<<ans[i]<<'\n';
	
	return 0;
}
```
