# [P17546 [JAG 2026 Summer Camp #2] Vibe Coding](https://www.luogu.com.cn/problem/P17546)
## Solution
先考虑钦定一些选 $A$，剩下的选 $B$，应该按什么顺序完成任务。    

$A$ 的总时间是 $\sum A_i$，$B$ 的总时间和完成顺序有关。  

记完成的 $k$ 个 $B$ 依次是 $p_1,p_2,\dots,p_k$。  
那么 $B$ 的总时间就是 $\sum_{i=1}^k (k-i+1)B_{p_i}$。  
把 $p$ 翻转一下，变成 $\sum_{i=1}^kiB_{p_i}$。

最小的话显然可以排序不等式，令 $B_{p_1},B_{p_2},\dots,B_{p_k}$ 单调不增即可。

于是先按照 $B$ 降序把所有 $(A_i,B_i)$ 排序，就可以直接 dp。

记 $f_{i,j}$ 为前 $i$ 个里面选了 $j$ 个为 $B$ 的最小花费，有 $f_{i,j}=\min(f_{i-1,j}+A_i,f_{i-1,j-1}+jB_i)$。  
为了方便转移，定义 $j \not \in [0,i]$ 的 $f_{i,j}=\infty$，初始 $f_{0,0}=0$。  
直接转移即可做到 $O(n^2)$。  

但是打表可以发现，转移是单调的，对于一个 $i$，会有一段前缀选的都是 $f_{i-1,j}+A_i$，剩下的后缀都是 $f_{i-1,j-1}+jB_i$。  
由于 $f_{i,0}$ 只能选 $A$，$f_{i,i}$ 只能选 $B$，这个分界点肯定在中间，会减少一些边界。  

记第一个选 $B$ 的 $j$ 为 $pos$，再对 $f$ 滚动一下那么可以描述转移：   
$\forall j \in [0,pos),f'_j \leftarrow f_j+A_i$。  
$\forall  j \in [pos,i],f'_j \leftarrow f_{j-1}+jB_i$。

可以用平衡树维护，相当于先在 $pos$ 的位置插入了一个 $f_{pos-1}$，然后对 $[0,pos)$ 做区间加 $A_i$，对 $[pos,i]$ 做区间加 $jB_i$。  

为了方便处理边界，平衡树可以插入 $f_{i+1}=\infty$。  

每个节点维护 $j$ 和 $f_j$，插入需要对 $j$ 做区间加，此时另外两个操作都是线性变换，可以直接 lazytag 做。  

找 $pos$ 显然可以直接在树上找。

由于需要 $f_{j-1}$，还需要维护子树最右边的值 $rf$，找的时候考虑一下左子树的 $rf$，修改的时候也要修改。   


最后遍历一遍平衡树就可以得到 $ans=\min_{j=0}^n f_j$。


这里写的 FHQ-Treap，时间 $O(n \log n)$ 空间 $O(n)$。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=2e5+5;
const ll INF=1e18;
int n;
#define pi pair<int,int>
#define fi first
#define se second
pi a[N];
mt19937 rng(chrono::steady_clock::now().time_since_epoch().count());
struct node{
	int lson,rson;
	unsigned pri;
	int sz;
	ll f,i;
	ll rf,ri;
	ll tx,ti,tix;
	void addi(ll x){
		i+=x;
		ri+=x;
		ti+=x;
	}
	void addx(ll x){
		f+=x;
		rf+=x;
		tx+=x;
	}
	void addix(ll x){
		f+=i*x;
		rf+=ri*x;
		tx+=ti*x;
		tix+=x;
	}
}t[N];
#define ls(p) t[p].lson
#define rs(p) t[p].rson
int rt,cnt;
inline int newnode(ll f,ll i){
	t[++cnt]={0,0,rng(),1,f,i,f,i,0,0,0};
	return cnt;
}
inline void up(int p){
	t[p].sz=t[ls(p)].sz+t[rs(p)].sz+1;
	if(rs(p)) t[p].rf=t[rs(p)].rf,t[p].ri=t[rs(p)].ri;
	else t[p].rf=t[p].f,t[p].ri=t[p].i;
}
inline void down(int p){
	if(t[p].tix){
		t[ls(p)].addix(t[p].tix);
		t[rs(p)].addix(t[p].tix);
		t[p].tix=0;
	}
	if(t[p].tx){
		t[ls(p)].addx(t[p].tx);
		t[rs(p)].addx(t[p].tx);
		t[p].tx=0;
	}
	if(t[p].ti){
		t[ls(p)].addi(t[p].ti);
		t[rs(p)].addi(t[p].ti);
		t[p].ti=0;
	}
}
inline void split(int p,int x,int &l,int &r){
	if(!p){l=r=0;return;}
	down(p);
	if(t[ls(p)].sz+1<=x){
		l=p;
		split(rs(l),x-t[ls(p)].sz-1,rs(l),r);
	}
	else{
		r=p;
		split(ls(r),x,l,ls(r));
	}
	up(p);
}
inline int merge(int l,int r){
	if(!l||!r) return l|r;
	if(t[l].pri>t[r].pri){
		down(l);
		rs(l)=merge(rs(l),r);
		up(l);
		return l;
	}
	else{
		down(r);
		ls(r)=merge(l,ls(r));
		up(r);
		return r;
	}
}
ll get(int p,int x){
	if(!p) return -1;
	if(t[p].i==x) return t[p].f;
	down(p);
	return x<t[p].i?get(ls(p),x):get(rs(p),x);
}
ll get(int j){return get(rt,j+1);}
ll calc(int p){
	if(!p) return INF;
	down(p);
	return min({calc(ls(p)),calc(rs(p)),t[p].f});
}
int find(int p,int x,int y,ll pf){
	if(!p) return -1;
	down(p);
	ll tmp=ls(p)?t[ls(p)].rf:pf;
	ll va=t[p].f+x,vb=tmp+t[p].i*y;
	if(vb<va){
		int z=find(ls(p),x,y,pf);
		return z==-1?t[p].i:z;
	}
	return find(rs(p),x,y,t[p].f);
}
int find(int i,int x,int y){
	int res=find(rt,x,y,2e18);
	return res==-1?i:res;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	rep(i,1,n) cin>>a[i].fi;
	rep(i,1,n) cin>>a[i].se;
	sort(a+1,a+n+1,[](pi x,pi y){return x.se>y.se;});
	rt=newnode(0,0);
	rt=merge(rt,newnode(INF,1));
	rep(i,1,n){
		int x=a[i].fi,y=a[i].se;
		int pos=find(i,x,y);
		ll f=get(rt,pos-1);
		int L,R;
		split(rt,pos,L,R);
		t[L].addx(x);
		t[R].addi(1);
		R=merge(newnode(f,pos),R);
		t[R].addix(y);
		rt=merge(L,R);
	}
	cout<<calc(rt)<<'\n';
	return 0;
}

```
