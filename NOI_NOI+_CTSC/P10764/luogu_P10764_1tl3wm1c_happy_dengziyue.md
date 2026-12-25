### 1 思路

给一个从大往小扫的做法（和已有题解不太一样）。

首先一个离散化，这样就只有本质不同的 $\Theta(N)$ 个高度。然后我们认为 $a_i\le b_i$。

假设固定柱子高度为 $h_i$。考虑一个问题：哪些格子在高度 $H$ 有积水？显然对于一个格子 $x$：有 $h_x<H$；存在 $y\in[1,x)$ 有 $h_y\ge H$；存在 $z\in(x,n]$ 有 $h_z\ge H$。

接下来考虑柱子高度不固定的情况。对于两侧的限制考虑“正难则反”。设：

+ $l_x$ 表示只考虑所有 $i\in[1,x)$ 且都有 $h_i<H$ 的方案数；
+ $r_x$ 表示只考虑所有 $i\in(x,n]$ 且都有 $h_i<H$ 的方案数；
+ $m_x$ 表示 $h_x<H$ 的方案数，即为 $[a_x<H]+[b_x<H]$。
+ $all$ 表示所有 $h_i<H$ 的方案数。

而格子 $x$ 在高度 $H$ 有积水的情况就是:

$$(2^{x-1}-l_x)\times(2^{n-x}-r_x)\times m_x$$

化简得：

$$2^{n-1}\times m_x-l_x\times2^{n-x}\times m_x-r_x\times2^{x-1}m_x+all$$

注意到，从高往低扫描，更新的本质就是单点修改 $m_x$、对 $l_x\times2^{n-x}$ 的值后缀乘和对 $r_x\times2^{x-1}$ 的值前缀乘（这里将 $2$ 的幂也放进来是为了方便维护）。因此，前三部分的和的维护是可以用线段树简单实现的，而 $all=\prod m_x=\prod([a_i<H]+[b_i<H])$，可以 $\Theta(1)$ 修改。

之所以是从高到低扫描（而非从低到高），是因为可以让 $l_x$、$r_x$ 和 $m_x$ 关于 $H$ 单调不升，这样修改时就是乘上 $\dfrac{1}{2}$ 或 $0$ 而不必涉及到 $0\to\N^+$ 的转化。

### 2 代码与记录

```cpp
#include<bits/stdc++.h>
using namespace std;
#define max_n 1000020
#define mod 1000000007ll
#define inv2 ((mod+1)/2)
long long pw2[max_n+2];
int n;
long long a[max_n+2];
long long b[max_n+2];
long long xx[max_n+2];
int xi=0;
vector<int>op[max_n+2];
long long can[max_n+2];//<H的方案数
long long cntc[max_n+2];
struct T{
	int l,r;
	long long sm,sl,sr,sml,smr;
	long long lal,lar;
}tr[300020<<2];
long long ans=0;
inline long long read(){
	long long res=0;
	char c=getchar();
	while(c<'0'||c>'9')c=getchar();
	while(c>='0'&&c<='9'){res=res*10+(c^48); c=getchar();}
	return res;
}
inline void pu(int o){
	tr[o].sm=(tr[o<<1].sm+tr[o<<1|1].sm)%mod;
	tr[o].sl=(tr[o<<1].sl+tr[o<<1|1].sl)%mod;
	tr[o].sr=(tr[o<<1].sr+tr[o<<1|1].sr)%mod;
	tr[o].sml=(tr[o<<1].sml+tr[o<<1|1].sml)%mod;
	tr[o].smr=(tr[o<<1].smr+tr[o<<1|1].smr)%mod;
}
inline void addtagl(int o,long long w){
	tr[o].sl=tr[o].sl*w%mod; tr[o].sml=tr[o].sml*w%mod;
	tr[o].lal=tr[o].lal*w%mod;
}
inline void addtagr(int o,long long w){
	tr[o].sr=tr[o].sr*w%mod; tr[o].smr=tr[o].smr*w%mod;
	tr[o].lar=tr[o].lar*w%mod;
}
inline void pd(int o){
	if(tr[o].lal!=1){
		addtagl(o<<1,tr[o].lal); addtagl(o<<1|1,tr[o].lal);
		tr[o].lal=1;
	}
	if(tr[o].lar!=1){
		addtagr(o<<1,tr[o].lar); addtagr(o<<1|1,tr[o].lar);
		tr[o].lar=1;
	}
}
inline void build(int o,int l,int r){
	tr[o]=(T){l,r,0,0,0,0,0,1,1};
	if(l>=r){
		tr[o].sm=2; tr[o].sl=pw2[n-1]; tr[o].sr=pw2[n-1];
		tr[o].sml=tr[o].sm*tr[o].sl%mod; tr[o].smr=tr[o].sm*tr[o].sr%mod;
		return;
	}
	int mid=(l+r)>>1;
	build(o<<1,l,mid);
	build(o<<1|1,mid+1,r);
	pu(o);
}
inline void updm(int o,int x,long long w){
	int l=tr[o].l,r=tr[o].r;
	if(l>=r){
		tr[o].sm=w; tr[o].sml=w*tr[o].sl%mod; tr[o].smr=w*tr[o].sr%mod;
		return;
	}
	pd(o);
	int mid=(l+r)>>1;
	if(x<=mid)updm(o<<1,x,w);
	else updm(o<<1|1,x,w);
	pu(o);
}
inline void updl(int o,int ql,int qr,long long w){
	int l=tr[o].l,r=tr[o].r;
	if(tr[o].sl==0)return;
	if(ql<=l&&r<=qr){addtagl(o,w); return;}
	pd(o);
	int mid=(l+r)>>1;
	if(ql<=mid)updl(o<<1,ql,qr,w);
	if(qr>mid)updl(o<<1|1,ql,qr,w);
	pu(o);
}
inline void updr(int o,int ql,int qr,long long w){
	int l=tr[o].l,r=tr[o].r;
	if(tr[o].sr==0)return;
	if(ql<=l&&r<=qr){addtagr(o,w); return;}
	pd(o);
	int mid=(l+r)>>1;
	if(ql<=mid)updr(o<<1,ql,qr,w);
	if(qr>mid)updr(o<<1|1,ql,qr,w);
	pu(o);
}
inline long long askall(){
	if(cntc[0])return 0;
	return pw2[cntc[2]];
}
int main(){
	pw2[0]=1; for(int i=1;i<=max_n;++i)pw2[i]=pw2[i-1]*2%mod;
	n=read();
	if(n<=2){printf("0\n"); return 0;}
	for(int i=1;i<=n;++i){a[i]=read(); xx[++xi]=a[i];}
	for(int i=1;i<=n;++i){
		b[i]=read(); xx[++xi]=b[i];
		if(a[i]>b[i])swap(a[i],b[i]);
	}
	sort(xx+1,xx+xi+1); xi=unique(xx+1,xx+xi+1)-xx-1;
	++xi; xx[xi]=xx[xi-1]+1;
	for(int i=1;i<=n;++i){
		a[i]=lower_bound(xx+1,xx+xi+1,a[i])-xx;
		b[i]=lower_bound(xx+1,xx+xi+1,b[i])-xx;
		op[a[i]].push_back(i); op[b[i]].push_back(i);
	}
	for(int i=1;i<=n;++i){can[i]=2; ++cntc[2];}
	build(1,1,n);
	for(int x=xi;x>=2;--x){
		for(auto u:op[x]){
			--cntc[can[u]]; ++cntc[--can[u]]; updm(1,u,can[u]); 
			if(can[u]==1){
				if(u<n)updl(1,u+1,n,inv2);
				if(1<u)updr(1,1,u-1,inv2);
			}
			else{
				if(u<n)updl(1,u+1,n,0);
				if(1<u)updr(1,1,u-1,0);
			}
		}
		long long res=0;
		res=(res+pw2[n-1]*tr[1].sm%mod)%mod;
		res=(res-tr[1].sml-tr[1].smr+mod*2)%mod;
		res=(res+askall()*n%mod)%mod;
		ans=(ans+res*(xx[x]-xx[x-1])%mod)%mod;
	}
	printf("%lld\n",(ans%mod+mod)%mod);
	return 0;
}
```

[记录传送门](https://www.luogu.com.cn/record/186276503)

By **dengziyue**
