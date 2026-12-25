区间查询 $\sum_{i=l}^r\max\left\{0,\min\left\{H,\max_{j=l}^ih_j,\max_{j=i}^rh_j\right\}-h_i\right\}$。

$\max_{j=l}^ih_j$ 从左到右不降，$\max_{j=i}^rh_j$ 从右到左不降，二分找一下：$[l,x]$ 为 $\max_{j=l}^ih_j$ 的贡献，$(x,y]$ 为 $H$ 的贡献，$(y,r]$ 为 $\max_{j=i}^rh_j$ 的贡献。

左边和右边相当于 P5648，直接倍增；中间的 $\sum_{i=l}^r\max\left\{0,H-h_i\right\}$ 为二维偏序，显然可以主席树做到 $O(n\log_2n)$。

将主席树换成小波树所有的点都可以跑进 1.2s。

::::info[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define int unsigned
#define ull unsigned long long
#define pcnt __builtin_popcountll
constexpr int N=5e5+5;
struct Wavelet{
	struct Bitset{
		ull b[(N>>6)+5],s[N];int p[(N>>6)+5];
		inline int ask(int k)noexcept{return p[k>>6]+pcnt(b[k>>6]&((1ull<<(k&63))-1));}
	}b[32];int p[32],t[N];
	inline void work(int a[],int n){
		int x=0,y=0;
		for(int i=31;~i;x=y=0,--i){
			for(int j=0;j<n;++j)a[j]>>i&1?(t[y++]=a[j],b[i].b[j>>6]|=1ull<<(j&63)):(a[x++]=a[j],b[i].s[j+1]=a[j]);
			for(int j=1,l=n>>6;j<=l;++j)b[i].p[j]=b[i].p[j-1]+pcnt(b[i].b[j-1]);
			for(int j=1;j<=n;++j)b[i].s[j]+=b[i].s[j-1];
			p[i]=x;__builtin_memcpy(a+x,t,sizeof(int)*y);
		}
	}inline pair<int,ull>count(int l,int r,int v){
		int ql,qr,res=0;ull sum=0;--l,++v;
		for(int i=31;~i;--i)
			ql=b[i].ask(l),qr=b[i].ask(r),
			(v>>i&1)?(res+=(r-qr)-(l-ql),sum+=b[i].s[r]-b[i].s[l],l=p[i]+ql,r=p[i]+qr):(l-=ql,r-=qr);
		return {res,sum};
	}
}w;
struct ST{
	int st[N],top,h[N];ll s[N],ns[N][20],ps[N][20];
	int nxt[N][20],pre[N][20];
	inline void work(int a[],int n){
		for(int i=1;i<=n;++i)s[i]=s[i-1]+a[i];
		for(int i=1,x;i<=n;st[++top]=i++)
			while(top&&a[i]>=a[st[top]])nxt[x=st[top]][0]=i,ns[x][0]=a[x]*(ll)(i-x-1)-(s[i-1]-s[x]),--top;
		for(int i=n;i;--i)for(int j=1;j<=18;++j)
			nxt[i][j]=nxt[nxt[i][j-1]][j-1],ns[i][j]=ns[i][j-1]+ns[nxt[i][j-1]][j-1];
		top=0;for(int i=n,x;i;st[++top]=i--)
			while(top&&a[i]>=a[st[top]])pre[x=st[top]][0]=i,ps[x][0]=a[x]*(ll)(x-i-1)-(s[x-1]-s[i]),--top;
		for(int i=1;i<=n;++i)for(int j=1;j<=18;++j)
			pre[i][j]=pre[pre[i][j-1]][j-1],ps[i][j]=ps[i][j-1]+ps[pre[i][j-1]][j-1];
		memcpy(h,a,sizeof(int)*(n+1));
	}
	inline ll query(int&l,int&r,int H){
		ll res=0;
		for(int j=18;~j;--j)
		(nxt[l][j]&&nxt[l][j]<=r&&h[nxt[l][j]]<=H)?(res+=ns[l][j],l=nxt[l][j]):1;
		(nxt[l][0]&&nxt[l][0]<=r&&h[l]<=H)?(res+=ns[l][0],l=nxt[l][0]):1;
		for(int j=18;~j;--j)(pre[r][j]>=l&&h[pre[r][j]]<=H)?(res+=ps[r][j],r=pre[r][j]):1;
		(pre[r][0]>=l&&h[r]<=H)?(res+=ps[r][0],r=pre[r][0]):1;
		return res;
	}
}t;
int n,q,e,h[N];ll ans,lastans,L,R,x;pair<int,ull>c;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>q>>e;
	for(int i=1;i<=n;++i)cin>>h[i];
	t.work(h,n),w.work(h+1,n);
	for(int i=1,l,r;i<=q;++i){
		cin>>L>>R>>x,e?(L^=lastans,R^=lastans,x^=lastans):1,l=L,r=R;
		if(l>r)swap(l,r);
		lastans=t.query(l,r,x);
		if(l+1<=r-1)c=w.count(l+1,r-1,x),lastans+=c.first*x-c.second;
		ans^=lastans;
	}cout<<ans;
    return 0;
}
```

::::
