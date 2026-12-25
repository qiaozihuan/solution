sto Eray orz

先不看修改。考虑先把所有长度相同的棍子两两配对，假设可以配 $p$ 对。注意到如果只使用这些棍子拼等腰三角形，它们总是能“完全”用完，即一定能拼出 $\lfloor\dfrac{2p}{3}\rfloor$ 个。证明就是你考虑选出长度最大的 $\lfloor\dfrac{2p}{3}\rfloor$ 对棍子，用剩下的做底边，容易发现这一定是可以做到的，且这么做数量也一定达到了上界。

于是现在只需要对所有只剩一根的棍子尝试去和一对棍子匹配，假设可以匹配 $k$ 个，答案就是 $k+\lfloor\dfrac{2(p-k)}{3}\rfloor$。注意到一对长度为 $len$ 的棍子可以匹配一根长度在 $[1,2len)$ 范围内的底边，这是一段前缀。所以我们按前缀大小从小到大满足条件即可。

注意到这个过程非常像括号匹配。具体地，如果有一根单独的长为 $i$ 的棍子，我们在 $i$ 处加一个左括号。如果有 $t$ 对长为 $j$ 的棍子，我们在 $2j-1$ 处加 $t$ 个右括号，求匹配括号数即可。加上修改后可以用线段树简单维护，复杂度 $\mathcal{O}((n+q)\log n)$。注意同一个位置可以同时存在左括号和右括号，可以自己匹配自己。

```cpp
#include<bits/stdc++.h>
#define int long long
#define L(x) ((x)<<1)
#define R(x) ((x)<<1|1)
#ifdef DEBUG
#define msg(args...) fprintf(stderr,args)
#else
#define msg(...) void()
#endif
using namespace std;
const int inf=1e18;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while (!isdigit(ch)){if (ch=='-') f=-1;ch=getchar();}
	while (isdigit(ch)){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
struct segtree{
	#define ls (p<<1)
	#define rs (p<<1|1)
	#define lson l,mid,ls
	#define rson mid+1,r,rs
	struct Node{
		int l,r,c;
	}c[3200005];
	void pushup(int p){
		int tmp=min(c[ls].l,c[rs].r);
		c[p].c=c[ls].c+c[rs].c+tmp;
		c[p].l=c[ls].l+c[rs].l-tmp;
		c[p].r=c[ls].r+c[rs].r-tmp;
	}
	void build(int l,int r,int p){
		if(l==r){
			c[p]=(Node){0,0,0};
			return;
		}
		int mid=(l+r)>>1;
		build(lson);build(rson);
		pushup(p);
	}
	void upd(int l,int r,int p,int x,int vl,int vr){
		if(l==r){
			c[p]=(Node){vl,vr,0};
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid)upd(lson,x,vl,vr);
		else upd(rson,x,vl,vr);
		pushup(p);
	}
	void add(int l,int r,int p,int x,int vl,int vr){
		if(l==r){
			c[p].l+=vl,c[p].r+=vr;
			return;
		}
		int mid=(l+r)>>1;
		if(x<=mid)add(lson,x,vl,vr);
		else add(rson,x,vl,vr);
		pushup(p);
	}
	#undef lson
	#undef rson
	#undef ls
	#undef rs
}Tr;
int c[200005];
signed main(){
	int n=read(),q=read(),p=0;
	for(int i=1;i<=n;i++)c[i]=read(),p+=c[i]/2;
	Tr.build(1,4*n,1);
	for(int i=1;i<=n;i++){
		if(c[i]%2==1)Tr.add(1,4*n,1,L(i),1,0);
		Tr.add(1,4*n,1,R(2*i-1),0,(c[i]/2));
	}
	while(q--){
		int x=read(),y=read();p-=c[x]/2;
		if(c[x]%2==1)Tr.add(1,4*n,1,L(x),-1,0);
		Tr.add(1,4*n,1,R(2*x-1),0,-(c[x]/2));
		c[x]+=y,p+=c[x]/2;
		if(c[x]%2==1)Tr.add(1,4*n,1,L(x),1,0);
		Tr.add(1,4*n,1,R(2*x-1),0,(c[x]/2));
		int k=Tr.c[1].c;printf("%lld\n",k+(2*(p-k)/3));
	}
	return 0;
}
```
