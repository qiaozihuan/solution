难调。

首先化简式子：$\prod\limits_{i=l}^r \binom{a_i}{\sum\limits_{j=l}^i a_j}=\frac{(\sum\limits_{i=l}^r a_i)!}{\prod\limits_{i=l}^r (a_i!)}$ 。

发现只需要维护 $(\sum\limits_{i=l}^r a_i)!$ 和 $\prod\limits_{i=l}^r (a_i!)$ 。

考虑分块，用并查集维护每一颗星星的亮度。

但是空间不够，可以将询问离线下来，一个块一个块的维护。

注意，这道题能预处理的都要预处理，比如说快速幂。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e5+5;
const int M=317;
const int mod=998244353;
const int inf=1e7;
int n,q,opt,l,r,x,y,a[N*50],b[N*50],fa[N*50],siz[N*50],idx=0;
int mp[N],qpow[N][320],invv[N][320];
int V,L[N],R[N],pos[N],num[N],sum[N];
int fac[inf+5],inv[N],F[N],G[N];
bool vis[N];
struct node{
	int opt,l,r,x,y,id;
}que[N];
int find(int x){
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=1ll*res*a%mod;
		a=1ll*a*a%mod;
		b>>=1;
	}
	return res;
}
void build(int l,int r,int x,int y){
	if(!mp[y]){
		mp[y]=++idx;
		fa[idx]=idx;
		a[idx]=y;
	}
	for(int i=l;i<=r;i++){
		if(a[find(i)]==x){
			fa[i]=mp[y];
			sum[pos[l]]=1ll*sum[pos[l]]*inv[x]%mod;
			sum[pos[l]]=1ll*sum[pos[l]]*fac[y]%mod;
			num[pos[l]]=num[pos[l]]-x+y;
			siz[mp[x]]--;
			siz[mp[y]]++;
		}
	}
}
void calc(int l,int r,int &f,int &g){
	for(int i=l;i<=r;i++){
		f+=a[find(i)];
		g=1ll*g*fac[a[find(i)]]%mod;
	}
}
int main(){
	scanf("%d%d",&n,&q);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]),b[i]=a[i];
	fac[0]=1;
	for(int i=1;i<=inf;i++)fac[i]=1ll*fac[i-1]*i%mod;
	inv[N-5]=ksm(fac[N-5],mod-2);
	for(int i=N-6;i>=0;i--)inv[i]=1ll*inv[i+1]*(i+1)%mod;
	V=(n-1)/M+1;
	for(int i=1;i<=V;i++){
		L[i]=R[i-1]+1;
		R[i]=i*M;
		sum[i]=1,num[i]=0;
	}
	R[V]=n;
	for(int i=1;i<=V;i++){
		for(int j=L[i];j<=R[i];j++)pos[j]=i;
	}
	idx=n;
	for(int i=1;i<=N-5;i++){
		qpow[i][0]=invv[i][0]=1;
		for(int j=1;j<=M;j++){
			qpow[i][j]=1ll*qpow[i][j-1]*fac[i]%mod;
			invv[i][j]=1ll*invv[i][j-1]*inv[i]%mod;
		}
	}
	for(int i=1;i<=q;i++){
		F[i]=0,G[i]=1;
		scanf("%d%d%d",&opt,&l,&r);
		if(opt==1){
			scanf("%d%d",&x,&y);
			que[i]={1,l,r,x,y,i};
		}else{
			que[i]={2,l,r,0,0,i};
			vis[i]=1;
		}
	}
	for(int i=1;i<=V;i++){
		for(int j=1;j<=idx;j++){
			a[j]=fa[j]=siz[j]=0;
		}
		for(int j=1;j<=N-5;j++)mp[j]=0;
		idx=n;
		for(int j=L[i];j<=R[i];j++){
			a[j]=b[j];
			sum[i]=1ll*sum[i]*fac[a[j]]%mod;
			num[i]=num[i]+a[j];
			if(!mp[a[j]]){
				mp[a[j]]=++idx;
				fa[idx]=idx;
				a[idx]=a[j];
			}
			siz[mp[a[j]]]++;
			fa[j]=mp[a[j]];
		}
		for(int j=1;j<=q;j++){
			l=que[j].l,r=que[j].r;
			x=que[j].x,y=que[j].y;
			if(pos[l]>i||pos[r]<i)continue;
			l=max(l,L[i]),r=min(r,R[i]);
			if(que[j].opt==1){
				if(x==y)continue;
				if(l==L[i]&&r==R[i]){
					if(!mp[y]){
						mp[y]=++idx;
						fa[idx]=idx;
						a[idx]=y;
					}
					fa[mp[x]]=mp[y];
					a[mp[x]]=y;
					num[i]=num[i]-siz[mp[x]]*(x-y);
					sum[i]=1ll*sum[i]*invv[x][siz[mp[x]]]%mod;
					sum[i]=1ll*sum[i]*qpow[y][siz[mp[x]]]%mod;
					siz[mp[y]]+=siz[mp[x]];
					siz[mp[x]]=0;
					mp[x]=0;
				}else{
					build(l,r,x,y);
				}
			}else{
				if(l==L[i]&&r==R[i]){
					F[que[j].id]+=num[i];
					G[que[j].id]=1ll*G[que[j].id]*sum[i]%mod;
				}else calc(l,r,F[que[j].id],G[que[j].id]);
			}
		}
	}
	for(int i=1;i<=q;i++){
		if(!vis[i])continue;
		F[i]=fac[F[i]];
		int ans=1ll*F[i]*ksm(G[i],mod-2)%mod;
		printf("%d\n",ans);
	}
	return 0;
}
```
