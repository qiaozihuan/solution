[P10045](https://www.luogu.com.cn/problem/P10045)。

见过这个 trick。

## 思路

考虑线段树，每个点维护一个多项式，即 $\prod_{i=l}^r (a_i+x)\pmod {2^{20}}$，这部分的贡献就是 $[x^0]\prod_{i=l}^r (a_i+x)$。

考虑区间加 $k$ 怎么做，即求 $[x^0]\prod_{i=l}^r(a_i+k+x)$，由于 $k$ 是偶数，而模数为 $2^{20}$，那么我们可以枚举 $k$ 的贡献，$[x^0]\sum_{i=0}^{19}k^{i}\left( [x^{i}]\left( \prod_{j=l}^r (a_i+x) \right) \right)$，同理可求出 $[x^1],[x^2],\cdots,[x^{19}]$ 的数值，多项式项数最多为 $t=20$，那么时间复杂度就是 $\mathcal O(nt^2\log n)$，可以过。


```cpp
#include <bits/stdc++.h>
#define ll long long
#define poly vector<int>
using namespace std;

const int L=20;
const int Maxn=3e5+6;
const int Mod=(1<<20)-1;
int n,Q;
int a[Maxn];
ll C[50][50];

inline poly operator *(const poly x,const poly y){
	int xn=x.size(),yn=y.size();
	poly z(min(xn+yn-1,L));
	for(int i=0;i<xn;i++)
		for(int j=0;j<yn and i+j<L;j++)
			z[i+j]=(z[i+j]+1ll*x[i]*y[j])&Mod;
	return z;
}
struct TREE{
	int l,r;
	poly ret; ll tag;
}tree[Maxn<<2];

inline void pushup(int node){
	tree[node].ret=tree[node<<1].ret*tree[node<<1|1].ret;
}
void buildtree(int node,int l,int r){
	tree[node].l=l,tree[node].r=r;
	if(l==r){
		tree[node].ret.resize(2);
		tree[node].ret[0]=a[l];
		tree[node].ret[1]=1;
		return ;
	}
	int mid=l+r>>1;
	buildtree(node<<1,l,mid);
	buildtree(node<<1|1,mid+1,r);
	pushup(node);
}

inline void spread(int node,int k){
	int l=tree[node].ret.size();
	tree[node].tag+=k; poly z(l);
	for(int i=0;i<l;i++){
		ll pk=1; 
		for(int j=0;i+j<l;j++){
			z[i]=(((1ll*pk*tree[node].ret[i+j])&Mod)*C[i+j][j]+z[i])&Mod;
			pk=(pk*k)&Mod;
		}	
	}
	tree[node].ret=z;
}
inline void pushdown(int node){
	if(!tree[node].tag) return ;
	tree[node].tag&=Mod;
	spread(node<<1,tree[node].tag);
	spread(node<<1|1,tree[node].tag);
	tree[node].tag=0;
}

void modify(int node,int l,int r,int k){
	if(tree[node].l>=l and tree[node].r<=r){
		spread(node,k);
		return ;
	}
	pushdown(node);
	int mid=tree[node].l+tree[node].r>>1;
	if(l<=mid) modify(node<<1,l,r,k);
	if(r>mid) modify(node<<1|1,l,r,k);
	pushup(node);
}
ll query(int node,int l,int r){
	if(tree[node].l>=l and tree[node].r<=r) return tree[node].ret[0];
	pushdown(node);
	int mid=tree[node].l+tree[node].r>>1;ll prd=1;
	if(l<=mid) prd=(prd*query(node<<1,l,r))&Mod;
	if(r>mid) prd=(prd*query(node<<1|1,l,r))&Mod;
	return prd;
}

int main(){
	for(int i=0;i<=20;i++){
		C[i][0]=1;
		for(int j=1;j<=i;j++)
			C[i][j]=(C[i-1][j]+C[i-1][j-1])%Mod;
	}

	scanf("%d%d",&n,&Q);
	for(int i=1;i<=n;i++) scanf("%d",&a[i]);
	buildtree(1,1,n);

	while(Q--){
		int opt,l,r,k;
		scanf("%d%d%d",&opt,&l,&r);
		if(opt==1){
			scanf("%d",&k);
			if(!k) continue;
			modify(1,l,r,k);
		}
		else{
			printf("%lld\n",query(1,l,r)&Mod);
		}
	}	

	return 0;
}
```
