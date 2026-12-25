# [P3688](https://www.luogu.com.cn/problem/P3688)

思路：首先不难发现给出代码求的是后缀和，又因为对 $2$ 取模，所以求的实际是 $sum_{l-1,r-1}$。所以误判的概率实际上是 $a_{l-1}=a_{r}$ 的概率，接下来大力分讨，记修改某个数的概率为 $p=\frac{1}{r-l+1}$，原本相同的概率为 $q$。

1. 对于 $l\in [1,L-1]$，$r\in[L,R]$，相同的概率为 $p\times q+(1-p)\times (1-q)$。
2. 对于 $l\in [L,R]$，$r\in[R+1,n]$，相同的概率为 $p\times q+(1-p)\times (1-q)$。
3. 对于 $l\in [L,R]$，$r\in[L,R]$，相同的概率为 $2p\times q+(1-2p)\times (1-q)$。

然后大力上动态开点树套树，但有种特殊情况，那就是 $l=1$，手模发现当 $l=1$ 时，就是求 $sum_{1,r}=sum_{r,n}$ 的概率，同样分讨一下：

1. 当 $r<L\vee r>R$，相同的概率为 $0$。
2. 其余情况相同概率为 $p$。

时间复杂度 $\mathcal{O}(n\log ^2 n)$

### code

```cpp
int n,m;
int root[(N<<2)+1000];
int tot;
struct segtree{
	struct tree{
		int ls,rs;
		int v;
	}t[40000000];
	inline int mul(int p,int q){
		return (1ll*p*q%mod+1ll*(1-p+mod)*(1-q+mod)%mod)%mod;
	}
	void changey(int &p,int l,int r,int L,int R,int P){
		if(!p){p=++tot,t[p].v=1;}
		if(L<=l&&R>=r){
			t[p].v=mul(t[p].v,P);
			return;
		}
		int mid=l+r>>1;
		if(L<=mid) changey(t[p].ls,l,mid,L,R,P);
		if(R>mid) changey(t[p].rs,mid+1,r,L,R,P);
	}
	void changex(int p,int l,int r,int lx,int rx,int ly,int ry,int P){
		if(lx<=l&&rx>=r){
			changey(root[p],1,n,ly,ry,P);
			return;
		}
		int mid=l+r>>1;
		if(lx<=mid) changex(p<<1,l,mid,lx,rx,ly,ry,P);
		if(rx>mid ) changex(p<<1|1,mid+1,r,lx,rx,ly,ry,P);
	}
	int queryy(int p,int l,int r,int pos){
		if(!p) return 1;
		if(l==r){
			return t[p].v;
		}
		int mid=l+r>>1;
		if(pos<=mid) return mul(queryy(t[p].ls,l,mid,pos),t[p].v);
		else return mul(queryy(t[p].rs,mid+1,r,pos),t[p].v);
	}
	int queryx(int p,int l,int r,int posx,int posy){
		if(l==r){
			return queryy(root[p],1,n,posy);
		}
		int mid=l+r>>1;
		if(posx<=mid) return mul(queryx(p<<1,l,mid,posx,posy),queryy(root[p],1,n,posy));
		else return mul(queryx(p<<1|1,mid+1,r,posx,posy),queryy(root[p],1,n,posy));
	}
}BIT;
inline int qpow(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=1ll*res*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return res;
}
inline void solve(){
	read(n,m);
	for(int i=1;i<=m;++i){
		int opt,l,r;
		read(opt,l,r);
		if(opt==1){
			int p=qpow(r-l+1,mod-2);
			if(l>1){
				BIT.changex(1,0,n,1,l-1,l,r,(1-p+mod)%mod);
				BIT.changex(1,0,n,0,0,1,l-1,0);
			}
			if(r<n){
				BIT.changex(1,0,n,l,r,r+1,n,(1-p+mod)%mod);
				BIT.changex(1,0,n,0,0,r+1,n,0);
			}
			BIT.changex(1,0,n,l,r,l,r,(1-p*2%mod+mod)%mod);
			BIT.changex(1,0,n,0,0,l,r,p);
		}else{
			write(BIT.queryx(1,0,n,l-1,r));
			putchar('\n');
		}
	}
}
```
