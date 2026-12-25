## 题意

有一个长度为 $n$ 的不可重正整数集合数组 $a$，$m$ 次操作：

- 给定 $[l,r]$ 和 $x$，$\forall i\in\set{l,l+1,\cdots.r}$，令 $a_i\gets a_i\cup x$；
- 给定 $[l,r]$，令 $S=\bigcup_{i=l}^r a_i$，求 $\sum_{i\in S}i$。

$1\le n,m,x\le 10^5$。

## 题解

线段树分治做法。

考虑不同的 $x$ 之间是互不影响的，因此对不同的 $x$ 分开考虑对询问的贡献。对于询问 $[ql,qr]$，设此时 $a$ 中包含 $x$ 的互不相交的区间分别有 $[l_1,r_1],[l_2,l_2],\cdots,[l_k,r_k]$，这其中可能有多个区间都与 $[ql,qr]$ 有交，但是贡献只能算一次。因此我们钦定只有与 $[ql,qr]$ 有交的 $[l_i,r_i]$ 中最靠左的一个区间有贡献。那么对于区间 $[l_i,r_i]$，设 $[l_0,r_0]=[0,0]$，它对询问 $[ql,qr]$ 有贡献当且仅当 $[ql,qr]\cup [l_i,r_i]\ne\varnothing$ 并且 $[ql,qr]\cup [l_{i-1},r_{i-1}]=\varnothing$，写成不等式就是：
$$
r_{i-1}<ql\le r_i,l_i\le qr\le 10^5
$$
而每个 $[l_i,r_i]$ 在操作过程中也会有一个生命周期 $[tl,tr]$，$tl$ 是加入 $[l_i,r_i]$ 的时刻，$tr$ 是它被其他连续段合并或操作结束的时刻。注意到对于同一个 $x$，一个连续段至多被合并一次，插入时至多新增 $2$ 个（首先是自己，其次是插入后其后继的信息可能会被更新），因此不同的 $x$ 连续段数量总和是 $O(m)$ 的。那么就可以把操作过程中得到的所有连续段都记录下来，表示成若干个元组 $(l_0,r_0,l_1,r_1,tl,tr,x)$，那么对于询问 $(l,r,t)$ 查询的就是所有满足：
$$
l_0\le l\le r_0,l_1\le r\le r_1,tl\le t\le tr
$$
的 $x$ 的和。

考虑线段树分治，对时间维开一个线段树，把所有元组按照 $[tl,tr]$ 插入到线段树上，那么每个询问相当于在 $O(\log n)$ 个线段树节点上做一个二维数点问题。时间复杂度 $O(n\log m\log n)$，但是若提前把所有操作、询问插入后再遍历线段树空间复杂度就是 $O(m\log n)$ 的。考虑先不提前插入，而是在 dfs 过程中维护两个序列 $p,q$ 表示在当前线段树的子树里的所有操作以及所有查询，解决完本层的二维数点后把 $p,q$ 分成传入左儿子的和右儿子的（对于 $p$ 中的元素可能出现会同时传入左右儿子的情况），再往下遍历。

具体实现可以在操作和询问的全局数组上用两个区间表示本轮涉及到的操作和询问，这样全程只会存储本轮可能用到的信息，空间复杂度 $O(m)$。

## 代码

```cpp
#include<bits/stdc++.h>
bool MemoryST;using namespace std;
#define ll long long
#define mk make_pair
#define open(x) freopen(#x".in","r",stdin),freopen(#x".out","w",stdout)
#define lowbit(x) ((x)&(-(x)))
#define lson l,mid,rt<<1
#define rson mid+1,r,rt<<1|1
#define BCNT __builtin_popcount
#define cost_time (1e3*clock()/CLOCKS_PER_SEC)<<"ms"
#define cost_space (abs(&MemoryST-&MemoryED)/1024.0/1024.0)<<"MB"
const int inf=0x3f3f3f3f;
const ll linf=1e18;
mt19937 rnd(random_device{}());
template<typename T>void chkmax(T&x,T y){x=max(x,y);}
template<typename T>void chkmin(T&x,T y){x=min(x,y);}
template<typename T>T abs(T x){return(x<0)?-x:x;}
const int maxn=1e5+5,V=1e5;
int n,m,pcnt,qcnt;
struct query{int l,r,t;}que[maxn],tmp2[maxn];
struct process{
	int l0,r0,l1,r1,tl,tr,val;
}pcs[maxn<<2],tmp1[maxn<<2];
struct set_element{
	int L,R,id;set_element(int x=0,int y=0,int z=0){L=x,R=y,id=z;}
	bool operator<(const set_element&oth)const{return L==oth.L?R<oth.R:L<oth.L;}
};set<set_element>seg[maxn];
void insert(int val,int l,int r,int t){
	if(seg[val].empty()){
		pcnt++,pcs[pcnt].l0=1,pcs[pcnt].r0=r,pcs[pcnt].l1=l,pcs[pcnt].r1=V,pcs[pcnt].tl=t,pcs[pcnt].val=val;
		seg[val].insert(set_element(l,r,pcnt));
	}else{
		set_element tmp(l,0,0);
		auto it=seg[val].upper_bound(tmp);
		if(it!=seg[val].begin()){
			it--;auto[L,R,id]=*it;if(R>=r)return;
			if(R>=l-1)pcs[id].tr=t-1,seg[val].erase(it),l=L;
		}for(it=seg[val].lower_bound(tmp);it!=seg[val].end()&&it->L<=r+1;it=seg[val].lower_bound(tmp)){
			auto[L,R,id]=*it;pcs[id].tr=t-1,seg[val].erase(it);
			if(R>=r){r=R;break;}
		}int cur;it=seg[val].insert(set_element(l,r,cur=++pcnt)).first;
		pcs[cur].r0=r,pcs[cur].l1=l,pcs[cur].r1=V,pcs[cur].tl=t,pcs[cur].val=val;
		if(it!=seg[val].begin())pcs[cur].l0=prev(it)->R+1;
		else pcs[cur].l0=1;
		if(it!=prev(seg[val].end())){
			auto[nl,nr,nxt]=*prev(it,-1);
			if(pcs[nxt].l0-1!=r){
				int nw=++pcnt;pcs[nxt].tr=t-1,pcs[nw]=pcs[nxt],pcs[nw].l0=r+1,pcs[nw].tl=t;
				seg[val].erase(prev(it,-1)),seg[val].insert(set_element(nl,nr,nw));
			}
		}
	}
}struct Line{
	int x,y0,y1,qid,val;
	Line(int a=0,int b=0,int c=0,int d=0,int e=0){x=a,y0=b,y1=c,qid=d,val=e;}
	bool operator<(const Line&oth)const{return x==oth.x?qid<oth.qid:x<oth.x;}
}t[maxn<<2];int cnt;ll ans[maxn];bitset<maxn>cap;
ll b[maxn];void add(int i,int x){for(;i<=n;i+=lowbit(i))b[i]+=x;}
ll ask(int i){ll res=0;for(;i;i-=lowbit(i))res+=b[i];return res;}
void solve(int L,int R,int pl,int pr,int ql,int qr){
	if(pl>pr||ql>qr)return;
	cnt=0;for(int i=pl;i<=pr;i++)if(pcs[i].tl<=L&&R<=pcs[i].tr)t[++cnt]=Line(pcs[i].l0,pcs[i].l1,pcs[i].r1,0,pcs[i].val),t[++cnt]=Line(pcs[i].r0+1,pcs[i].l1,pcs[i].r1,0,-pcs[i].val);
	for(int i=ql;i<=qr;i++)t[++cnt]=Line(que[i].l,que[i].r,0,que[i].t,0);
	sort(t+1,t+cnt+1);
	for(int i=1;i<=cnt;i++){
		auto[x,y,z,qid,val]=t[i];
		if(qid)ans[qid]+=ask(y);
		else add(y,val),add(z+1,-val);
	}if(L<R){
		int mid=(L+R)>>1,a=pl,b=pr,v=ql,w=qr;
		for(int i=pl;i<=pr;i++)tmp1[!(pcs[i].tl<=L&&R<=pcs[i].tr)&&pcs[i].tl<=mid?a++:b--]=pcs[i];
		for(int i=ql;i<=qr;i++)tmp2[que[i].t<=mid?v++:w--]=que[i];
		for(int i=pl;i<=pr;i++)pcs[i]=tmp1[i];
		for(int i=ql;i<=qr;i++)que[i]=tmp2[i];
		solve(L,mid,pl,a-1,ql,v-1),a=pl,b=pr;
		for(int i=pl;i<=pr;i++)tmp1[!(pcs[i].tl<=L&&R<=pcs[i].tr)&&mid<pcs[i].tr?a++:b--]=pcs[i];
		for(int i=pl;i<=pr;i++)pcs[i]=tmp1[i];
		solve(mid+1,R,pl,a-1,v,qr);
	}
}
bool MemoryED;int main(){
	getchar(),getchar(),scanf("%d%d",&n,&m);
	for(int i=1,op,l,r,x;i<=m;i++){
		scanf("%d%d%d",&op,&l,&r);
		if(op==1)scanf("%d",&x),insert(x,l,r,i);
		else cap[i]=1,que[++qcnt]=query{l,r,i};
	}for(int val=1;val<=V;val++)
		for(auto[l,r,id]:seg[val])pcs[id].tr=m;
	solve(1,m,1,pcnt,1,qcnt);
	for(int i=1;i<=m;i++)if(cap[i])printf("%lld\n",ans[i]);
	return 0;
}
```
