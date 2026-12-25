# [P17826 [COCI 2026/2027 #1] 水 / Voda](https://www.luogu.com.cn/problem/P17826)
## Description
维护一个长度为 $n$ 的序列 $a_1,a_2,\dots,a_n$。  
有 $m$ 次操作，分为 $5$ 种类型。

1. 给出 $p,x$，$a_p \leftarrow x$。
2. 给出 $l,r,x$，$\forall i \in [l,r]$，$a_i \leftarrow x$。
3. 给出 $l,r,x$，$\forall i \in [l,r]$，$a_i \leftarrow a_i+x$。
4. 给出 $l,r$，求 $\sum_{i=l}^r[\max_{j=l}^ia_j=a_i \lor \max_{j=i}^r a_j=a_i]$。
5. 给出 $l,r$，求 $\sum_{i=l}^r \min(\max_{j=l}^ia_j,\max_{j=i}^r a_j)-a_i$。

## Solution  
显然是个数据结构题。  
先看询问，决定如何维护信息。

对于区间 $[l,r]$，记 $p_i=\max_{j=l}^i a_j$，$s_i=\max_{j=i}^r a_j$，$mx=\max_{j=l}^r a_j$。

先是询问 $4$，$\sum_{i=l}^r[p_i=a_i \lor s_i=a_i]$。  
考虑容斥为 $\sum_{i=l}^r[p_i=a_i]+\sum_{i=l}^r[s_i=a_i]-\sum_{i=l}^r[p_i=a_i \land s_i=a_i]$。  
由于 $[l,i] \cup [i,r]=[l,r]$，$p_i=a_i \land s_i=a_i$ 相当于 $a_i=mx$。  
式子变为 $\sum_{i=l}^r[p_i=a_i]+\sum_{i=l}^r[s_i=a_i]-\sum_{i=l}^r[a_i=mx]$。

然后是询问 $5$，$\sum_{i=l}^r \min(p_i,s_i)-a_i$。  
容斥为 $\sum_{i=l}^r s_i+p_i-\max(s_i,p_i)-a_i$。  
由于 $[l,i] \cup [i,r]=[l,r]$，$\max(s_i,p_i)=mx$。  
式子变为 $\sum_{i=l}^rs_i+p_i-a_i-mx=\sum_{i=l}^r s_i+\sum_{i=l}^r p_i-\sum_{i=l}^r a_i-(r-l+1)mx$。

所以需要维护 $\max_{i=l}^r a_i$，$\sum_{i=l}^r[a_i=mx]$，$\sum_{i=l}^r a_i$，$\sum_{i=l}^r[p_i=a_i]$，$\sum_{i=l}^r[s_i=a_i]$，$\sum_{i=l}^r s_i$，$\sum_{i=l}^r p_i$。

前面三种显然可以直接线段树维护区间最大值，区间最大值个数，区间和。  

后面四种可以在线段树上单侧递归维护。

### 单侧递归维护 $\sum [p_i=a_i]$ 和 $\sum p_i$  
先考虑如何在线段树上上传信息。

左区间的信息显然不变。  
右区间的 $p_i$ 需要和 $\max_{i=l}^{mid} a_i$ 取 $\max$。

考虑在线段树上实现以下函数：  
$f(u,x)$ 表示把给定 $u$ 区间中的 $p_i$ 和 $x$ 取 $\max$，不进行修改，返回操作后的 $\sum [p_i=a_i]$ 和 $\sum p_i$。

记 $I_u$ 是节点 $u$ 的区间，$pc_u=\sum_{i \in I_u} [p_i=a_i]$，$ps_u=\sum_{i \in I_u}p_i$。

由于前缀最值从左往右单调不增，被更改的 $p_i$ 只会是一段前缀。  
显然可以直接在线段树上二分。  

如果到达叶子，直接返回 $([a_i \geq x],\max(a_i,x))$。  
否则如果 $\max_{i=l}^{mid} a_i \geq x$，说明分界点在 $[l,mid]$，递归左区间 $f(ls,x)$，右区间不变，为 $(pc_u-pc_{ls},ps_u-ps_{ls})$。  
否则分界点在 $(mid,r]$，左区间被覆盖，贡献为 $(0,x \cdot len_{ls})$，递归右区间 $f(rs,x)$。

由于每次到了叶子就会返回，否则向两个儿子中的一个递归，$f(u,x)$ 的递归次数相当于 $u$ 在线段树上的高度，为 $O(\log n)$。

这样可以完成 $O(\log n)$ 的上传。  
$\sum [s_i=a_i]$ 和 $\sum s_i$ 同理。 

然后考虑如何进行修改和查询。  

1. 单点修改：直接修改叶子，一直上传即可。
2. 区间赋值：考虑 lazytag，记 $ct$ 为赋值标记，在操作的时候下传标记即可。
3. 区间加：同样 lazytag，记 $at$ 为加标记，和赋值一起下传即可，需要注意顺序。
4. $\sum a_i$，$\max a_i$，$\sum [a_i=mx]$：都是简单信息，直接查询即可。
5. $\sum p_i$ 等：需要注意顺序，前面的区间会对后面的有影响，需要使用 $f(u,mx_v)$ 计算考虑前 / 后面区间最值贡献后的 $p_i$。


具体细节可以看代码。

分析可以得到时间复杂度为 $O(n \log n+q \log^2n)$，空间复杂度为 $O(n)$。

## Code
:::info[有点长，折叠了]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int N=2e5+5;
int n,q;
int a[N];
#define pil pair<int,ll>
#define fi first
#define se second
inline pil operator + (const pil &x,const pil &y){return {x.fi+y.fi,x.se+y.se};}
inline pil operator - (const pil &x,const pil &y){return {x.fi-y.fi,x.se-y.se};}
struct node{
	int len;
	ll sum;
	int mx,c;
	pil pre,suf;
	int at,ct;
	void add(ll x){
		sum+=x*len;
		mx+=x;
		pre.se+=x*len;
		suf.se+=x*len;
		at+=x;
	}
	void chg(ll x){
		sum=x*len;
		mx=x;
		c=len;
		pre=suf={len,sum};
		at=0;
		ct=x;
	}
}t[N<<2];
#define ls p<<1
#define rs p<<1|1
#define mid ((pl+pr)>>1)
void down(int p){
	if(t[p].ct!=-1){
		t[ls].chg(t[p].ct);
		t[rs].chg(t[p].ct);
		t[p].ct=-1;
	}
	if(t[p].at){
		t[ls].add(t[p].at);
		t[rs].add(t[p].at);
		t[p].at=0;
	}
}
pil Pre(int p,int x){
	if(t[p].len==1) return {t[p].mx>=x,max(t[p].mx,x)};
	down(p);
	if(t[ls].mx>=x) return Pre(ls,x)+t[p].pre-t[ls].pre;
	return Pre(rs,x)+(pil){0,1ll*x*t[ls].len};
}
pil Suf(int p,int x){
	if(t[p].len==1) return {t[p].mx>=x,max(t[p].mx,x)};
	down(p);
	if(t[rs].mx>=x) return Suf(rs,x)+t[p].suf-t[rs].suf;
	return Suf(ls,x)+(pil){0,1ll*x*t[rs].len};
}
void up(int p){
	t[p].mx=max(t[ls].mx,t[rs].mx);
	t[p].sum=t[ls].sum+t[rs].sum;
	t[p].c=(t[ls].mx>=t[rs].mx?t[ls].c:0)+(t[rs].mx>=t[ls].mx?t[rs].c:0);
	t[p].pre=Pre(rs,t[ls].mx)+t[ls].pre;
	t[p].suf=Suf(ls,t[rs].mx)+t[rs].suf;
}
void build(int p,int pl,int pr){
	t[p].len=pr-pl+1;
	t[p].ct=-1;
	if(pl==pr) t[p]={1,a[pl],a[pl],1,{1,a[pl]},{1,a[pl]},0,-1};
	else build(ls,pl,mid),build(rs,mid+1,pr),up(p);
}
void add(int p,int pl,int pr,int l,int r,int x){
	if(l<=pl&&pr<=r) return t[p].add(x);
	down(p);
	if(l<=mid) add(ls,pl,mid,l,r,x);
	if(r>mid) add(rs,mid+1,pr,l,r,x);
	up(p);
}
void updt(int p,int pl,int pr,int x,int v){
	if(pl==pr){t[p]={1,v,v,1,{1,v},{1,v},0,-1};return;}
	down(p);
	x<=mid?updt(ls,pl,mid,x,v):updt(rs,mid+1,pr,x,v);
	up(p);
}
void cov(int p,int pl,int pr,int l,int r,int x){
	if(l<=pl&&pr<=r) return t[p].chg(x);
	down(p);
	if(l<=mid) cov(ls,pl,mid,l,r,x);
	if(r>mid) cov(rs,mid+1,pr,l,r,x);
	up(p);
}
pil qpre(int p,int pl,int pr,int l,int r,int &mx){
	if(l<=pl&&pr<=r){
		pil res=Pre(p,mx);
		mx=max(mx,t[p].mx);
		return res;
	}
	down(p);
	pil res={0,0};
	if(l<=mid) res=res+qpre(ls,pl,mid,l,r,mx);
	if(r>mid) res=res+qpre(rs,mid+1,pr,l,r,mx);
	return res;
}
pil qsuf(int p,int pl,int pr,int l,int r,int &mx){
	if(l<=pl&&pr<=r){
		pil res=Suf(p,mx);
		mx=max(mx,t[p].mx);
		return res;
	}
	down(p);
	pil res={0,0};
	if(r>mid) res=res+qsuf(rs,mid+1,pr,l,r,mx);
	if(l<=mid) res=res+qsuf(ls,pl,mid,l,r,mx);
	return res;
}
struct tmp{
	int mx,cnt;
	ll sum;
};
tmp operator + (const tmp &x,const tmp &y){return {max(x.mx,y.mx),(x.mx>=y.mx?x.cnt:0)+(y.mx>=x.mx?y.cnt:0),x.sum+y.sum};}
tmp query(int p,int pl,int pr,int l,int r){
	if(l<=pl&&pr<=r) return {t[p].mx,t[p].c,t[p].sum};
	down(p);
	if(r<=mid) return query(ls,pl,mid,l,r);
	if(l>mid) return query(rs,mid+1,pr,l,r);
	return query(ls,pl,mid,l,r)+query(rs,mid+1,pr,l,r);
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	rep(i,1,n) cin>>a[i];
	build(1,1,n);
	while(q--){
		int op,l,r,x;
		cin>>op;
		if(op==1) cin>>l>>x,updt(1,1,n,l,x);
		else if(op==2) cin>>l>>r>>x,cov(1,1,n,l,r,x);
		else if(op==3) cin>>l>>r>>x,add(1,1,n,l,r,x);
		else{
			cin>>l>>r;
			int p=0,s=0;
			pil pre=qpre(1,1,n,l,r,p),suf=qsuf(1,1,n,l,r,s);
			tmp res=query(1,1,n,l,r);
			if(op==4) cout<<pre.fi+suf.fi-res.cnt<<'\n';
			else cout<<pre.se+suf.se-1ll*res.mx*(r-l+1)-res.sum<<'\n';
		}
	}
	return 0;
}

```
:::
