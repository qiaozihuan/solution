感觉还是很难的啊，为啥大家都会。

### 思路

首先有一些显然的观察，假设我们已经选好了 $y$，则 $x$ 一定取 $[l,y-1]$ 的最大值，$z$ 一定取 $[y+1,r]$ 的最大值，进一步的，$x$ 和 $z$ 中一定有一个是最大值。

考虑把最大值拉出来，先认为它是 $z$，另一种情况是类似的，考虑把剩下区间的前缀最大值扣出来设为序列 $p$，那么对于每一个点，若其是 $y$，则 $x$ 是 $\max\limits_{p_i<y}p_i$。

接下来根据 $y$ 是否在 $p$ 上进行分讨。

若 $y$ 在 $p$ 上，我们只需要找到最大的 $y$ 即可，你发现直接从后往前枚举 $p$ 上的点，最多只会枚举 $\log$ 次，假设当前 $y=p_i,x=p_{i-1}$，有 $B_y-B_x>B_z-B_y$，当 $y$ 变成 $p_{i-1}$ 时，$B_z-B_y$ 会变成 $B_z-B_x=B_z-B_y+B_y-B_x$，所以 $B_z-B_x\ge2\cdot(B_z-B_y)$，因此至多失败 $\log$ 次。

若 $y$ 不在 $p$ 上，此时限制一定成立，我们只需要在上面枚举的过程中每次取最大值更新答案即可。

发现我们只需要支持区间加，区间最大值和最大值位置，线段树维护即可。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
const int inf=1e18;
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[1000010];struct seg{int l,r,tag;array<int,2>mx;}t[4000010];
#define lson now<<1
#define rson now<<1|1
void build(int now,int l,int r){
	t[now]={l,r};if(l==r){t[now].mx={a[l],l};return ;}
	int mid=(l+r)>>1;build(lson,l,mid);build(rson,mid+1,r);t[now].mx=max(t[lson].mx,t[rson].mx);
}
void puttag(int now,int v){t[now].mx[0]+=v;t[now].tag+=v;}
void pushdown(int now){if(!t[now].tag) return ;puttag(lson,t[now].tag);puttag(rson,t[now].tag);t[now].tag=0;}
void modify(int now,int l,int r,int v){
	if(l<=t[now].l&&t[now].r<=r){puttag(now,v);return ;}
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;if(l<=mid) modify(lson,l,r,v);if(mid<r) modify(rson,l,r,v);t[now].mx=max(t[lson].mx,t[rson].mx);
}
array<int,2>query(int now,int l,int r){
	if(l<=t[now].l&&t[now].r<=r) return t[now].mx;
	pushdown(now);int mid=(t[now].l+t[now].r)>>1;array<int,2>res={-inf,0};if(l<=mid) res=max(res,query(lson,l,r));if(mid<r) res=max(res,query(rson,l,r));return res;
}
signed main(){
	n=read();m=read();for(int i=1;i<=n;i++) a[i]=read();build(1,1,n);
	while(m--){
		int op=read(),l=read(),r=read();
		if(op==1){
			int ans=-1e18;auto mx=query(1,l,r);
			if(l<mx[1]){
				auto Y=query(1,l,mx[1]-1);if(Y[1]+1<mx[1]) ans=max(ans,Y[0]+query(1,Y[1]+1,mx[1]-1)[0]+mx[0]);
				for(;Y[1]>l;){
					auto X=query(1,l,Y[1]-1);if(X[1]+1<Y[1]) ans=max(ans,X[0]+query(1,X[1]+1,Y[1]-1)[0]+mx[0]);
					if(Y[0]-X[0]<=mx[0]-Y[0]){ans=max(ans,X[0]+Y[0]+mx[0]);break;}Y=X;
				}
			}if(mx[1]<r){
				auto Y=query(1,mx[1]+1,r);if(mx[1]<Y[1]-1) ans=max(ans,mx[0]+query(1,mx[1]+1,Y[1]-1)[0]+Y[0]);
				for(;Y[1]<r;){auto Z=query(1,Y[1]+1,r);
					if(Y[1]<Z[1]-1) ans=max(ans,mx[0]+query(1,Y[1]+1,Z[1]-1)[0]+Z[0]);
					if(Y[0]-mx[0]<=Z[0]-Y[0]){ans=max(ans,mx[0]+Y[0]+Z[0]);break;}Y=Z;
				}
			}if(ans==-1e18) cout<<"No\n";else cout<<ans<<'\n';
		}else{int v=read();modify(1,l,r,v);}
	}
	return 0;
}
```
