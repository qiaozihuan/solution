按照左端点排序，这一步是为了让所有区间左边的和它不交的区间对它造成贡献，同时我们取的时候也可以按照左端点从小到大取。

定义 $f_{i,r,0/1}$ 表示当前处理的是第 $i$ 个区间，最大的右端点为 $r$，颜色为 $0/1$ 的方案数，注意开始时先把 $l,r$ 离散化，$m$ 为离散化后值的上界。

考虑 $(l,r,c)$ 的贡献：

- 不取，有：$f_{i,\_,\_}\gets f_{i-1,\_,\_}$。

- 上一个最大的右端点的区间和它颜色不同，那么它们一定不交：$f_{i,r,c}\gets f_{i,r,c}+\sum\limits_{k=1}^{l-1}f_{i-1,k,1-c}$。

- 上一个最大的右端点的区间和它颜色不同，那么我们就要考虑这两个 $r$ 的大小关系，若原来的 $R<r$，那么此时贡献的右端点就是 $r$，即：$f_{i,r,c}\gets f_{i,r,c}+\sum\limits_{k=1}^{r-1} f_{i-1,k,c}$。

- 否则 $R\ge r$，那么贡献的是原来的 $R$，因此有 $\forall r'\in[r,m],f_{i,r',m}\gets f_{i,r',m}+f_{i-1,r,m}$，即 $f_{i,r',m}\gets 2f_{i,r',m}$。

注意到第一个直接继承即可，然后第二三个是单点加，第四个是区间乘，直接线段树维护即可。

THUWC Day1 T1 也可以用同样的方法解决。

```cpp
#include<bits/stdc++.h>
#define ls p<<1
#define rs p<<1|1
#define int long long
#define endl '\n'
using namespace std;
const int N=1e5+5,mod=998244353;
int T,n,m,lsh[N<<1],t[N<<3][2],tag[N<<3][2];
struct node{
	int l,r,c;
	bool operator <(const node &o) const{ return l<o.l; }
}f[N];
void build(int p,int l,int r){
	t[p][0]=t[p][1]=0,tag[p][0]=tag[p][1]=1;
	if(l==r) return;
	int mid=l+r>>1;
	build(ls,l,mid),build(rs,mid+1,r);
}
void pushdown(int p){
	t[ls][0]=t[ls][0]*tag[p][0]%mod,tag[ls][0]=tag[ls][0]*tag[p][0]%mod;
	t[rs][0]=t[rs][0]*tag[p][0]%mod,tag[rs][0]=tag[rs][0]*tag[p][0]%mod;
	t[ls][1]=t[ls][1]*tag[p][1]%mod,tag[ls][1]=tag[ls][1]*tag[p][1]%mod;
	t[rs][1]=t[rs][1]*tag[p][1]%mod,tag[rs][1]=tag[rs][1]*tag[p][1]%mod;
	tag[p][0]=tag[p][1]=1;
}
void add(int p,int l,int r,int c,int pos,int val){
	if(l==r){
		t[p][c]=(t[p][c]+val)%mod;
		return;
	}
	pushdown(p);
	int mid=l+r>>1;
	if(pos<=mid) add(ls,l,mid,c,pos,val);
	else add(rs,mid+1,r,c,pos,val);
	t[p][0]=(t[ls][0]+t[rs][0])%mod;
	t[p][1]=(t[ls][1]+t[rs][1])%mod;
}
void mul(int p,int l,int r,int c,int ql,int qr){
	if(ql<=l&&r<=qr){
		tag[p][c]=tag[p][c]*2%mod;
		t[p][c]=t[p][c]*2%mod;
		return;
	}
	pushdown(p);
	int mid=l+r>>1;
	if(ql<=mid) mul(ls,l,mid,c,ql,qr);
	if(mid<qr) mul(rs,mid+1,r,c,ql,qr);
	t[p][0]=(t[ls][0]+t[rs][0])%mod;
	t[p][1]=(t[ls][1]+t[rs][1])%mod;
}
int qsum(int p,int l,int r,int c,int ql,int qr){
	if(ql>qr) return 0;
	if(ql<=l&&r<=qr) return t[p][c];
	pushdown(p);
	int mid=l+r>>1,res=0;
	if(ql<=mid) res=(res+qsum(ls,l,mid,c,ql,qr))%mod;
	if(mid<qr) res=(res+qsum(rs,mid+1,r,c,ql,qr))%mod;
	return res;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n;
		for(int i=1;i<=n;++i) cin>>f[i].l>>f[i].r>>f[i].c,lsh[i]=f[i].l,lsh[i+n]=f[i].r;
		sort(lsh+1,lsh+2*n+1);
		m=unique(lsh+1,lsh+2*n+1)-lsh-1;
		for(int i=1;i<=n;++i) f[i].l=lower_bound(lsh+1,lsh+m+1,f[i].l)-lsh,f[i].r=lower_bound(lsh+1,lsh+m+1,f[i].r)-lsh;
		sort(f+1,f+n+1);
		build(1,1,m);
		for(int i=1;i<=n;++i){
			mul(1,1,m,f[i].c,f[i].r,m);
			add(1,1,m,f[i].c,f[i].r,(qsum(1,1,m,f[i].c^1,1,f[i].l-1)+qsum(1,1,m,f[i].c,1,f[i].r-1)+1)%mod);
		}
		cout<<(qsum(1,1,m,0,1,m)+qsum(1,1,m,1,1,m)+1)%mod<<endl;
	}
	return 0;
}
```
