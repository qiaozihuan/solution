发现血量一样时就是括号匹配，血量不一样也能类比括号匹配，当位置 $i$ 标为 $0$ 时记 $x_i=a_i$，否则 $x_i=-a_i$。记 $Sx$ 为 $x$ 的前缀和，位置 $i$ 为 $0$ 能留下当且仅当 $Sx_i=\max\limits_{j\leq i} Sx_j$，为 $1$ 能留下当且仅当 $Sx_{i-1}=\max\limits_{j\geq i-1} Sx_j$。

对 $(赋值方式，01 分类个数)$ 计数，容易发现最后一个留下的 $0$ 早于第一个留下的 $1$，因此令 $f_{i,j,s,lim,0/1}$ 表示前 $i$ 个数字和为 $j$，直线图高度 $s$，当状态为 $0$ 时记录留下 $0$ 的最小血量，否则记录前缀 $1$ 对后缀的血量限制。

$s$ 在前缀完全没用，考虑进行前后缀拼接，令 $f_{i,j,k}$ 表示 $[1,i]$，$\sum a=j$，$0$ 留下的最小血量为 $k+eps$ 的乘积和，$g_{i,j,k}$ 表示 $[i,n]$，$\sum a=j$，$1$ 留下最小血量为 $k+eps$ 的乘积和。

容易完成转移，$fx_{i,j}$ 表示 $[1,i]$，$i$ 位置 $0$ 留下或恰好和前面同归于尽，$\sum a=j$，$gx_{i,j}$ 表示 $[i,n]$，$i$ 位置 $1$ 留下，$\sum a=j$。则答案为 $\sum fx_{i,j}gx_{i+1,m-j}$。容易完成 $O(nm^3)$ 的转移，维护正斜向、反斜向、$k$ 位置前缀和即可做到 $O(nm^2)$，轻微卡常。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll mod=998244353;
void upd(ll &x,ll y){
	x+=y;
	if(x>=mod) x-=mod;
}
int n,m,a[505];
ll p[505];
ll f[2][505][505],g[2][505][505];
ll fx[505][505],gx[505][505];
//fx_{i,j} 表示[1,i]，i位置0留下或恰好和前面同归于尽，\sum a=j乘积
//gx_{i,j} 表示[i,n]，i位置1留下，\sum a=j乘积 
//f_{i,j,k} 表示[1,i]，\sum a=j，0留下的最小血量为k+eps 
//g_{i,j,k} 表示[i,n]，\sum a=j，1留下的最小血量为k+eps
//0<eps<1
ll sumk[505][505],sumjpk[505][505],sumjmk[505][505];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i];
	}
	for(int i=1;i<=n;i++) cin>>p[i];
	fx[0][0]=1,gx[n+1][0]=1;
	f[0][0][0]=1;
	for(int i=1;i<=n;i++){
		int now=i&1,lst=!now;
		memset(f[now],0,sizeof(f[now]));
		for(int j=0;j<=m;j++){
			sumk[j][0]=f[lst][j][0];
			for(int k=1;k<=m;k++) sumk[j][k]=sumk[j][k-1],upd(sumk[j][k],f[lst][j][k]);
		}
		for(int j=0;j<=m;j++){
			for(int k=0;k<=m;k++){
				sumjpk[j][k]=f[lst][j][k];
				if(j&&k) upd(sumjpk[j][k],sumjpk[j-1][k-1]);
			}
		}
		for(int j=0;j<=m;j++){
			for(int k=m;k>=0;k--){
				sumjmk[j][k]=f[lst][j][k];
				if(j&&k<m) upd(sumjmk[j][k],sumjmk[j-1][k+1]);
			}
		}
		for(int j=1;j<=m;j++){
			auto F=f[now][j]; 
			if(a[i]){
				if(j>=a[i]) for(int k=0;k<=j;k++){
					ll coef=1;
					if(a[i]>k) coef=p[i];
					ll v=f[lst][j-a[i]][k]*coef%mod;
					upd(F[max(0,k-a[i])],v);
					if(k+a[i]<=m) upd(F[k+a[i]],f[lst][j-a[i]][k]);
					if(a[i]>=k) upd(fx[i][j],v);
				}
			}else{
				for(int val=1;val<=j;val++){
					ll v=sumk[j-val][val-1]*p[i]%mod;
					upd(fx[i][j],v);
					upd(fx[i][j],f[lst][j-val][val]);
					upd(F[0],v);
				}
				for(int k=0;k<=m;k++){
					if(k>0) upd(F[k],sumjpk[j-1][k-1]);
					if(k<m) upd(F[k],sumjmk[j-1][k+1]);
				}
			}
		}
	}
	g[(n+1)&1][0][0]=1;
	for(int i=n;i>=1;i--){
		int now=i&1,lst=!now;
		memset(g[now],0,sizeof(g[now]));
		for(int j=0;j<=m;j++){
			sumk[j][0]=g[lst][j][0];
			for(int k=1;k<=m;k++) sumk[j][k]=sumk[j][k-1],upd(sumk[j][k],g[lst][j][k]);
		}
		for(int j=0;j<=m;j++){
			for(int k=0;k<=m;k++){
				sumjpk[j][k]=g[lst][j][k];
				if(j&&k) upd(sumjpk[j][k],sumjpk[j-1][k-1]);
			}
		}
		for(int j=0;j<=m;j++){
			for(int k=m;k>=0;k--){
				sumjmk[j][k]=g[lst][j][k];
				if(j&&k<m) upd(sumjmk[j][k],sumjmk[j-1][k+1]);
			}
		}
		for(int j=1;j<=m;j++){
			auto G=g[now][j];
			if(a[i]){
				if(j>=a[i]) for(int k=0;k<=j;k++){
					ll coef=1;
					if(a[i]>k) coef=p[i];
					ll v=g[lst][j-a[i]][k]*coef%mod;
					upd(G[max(0,k-a[i])],v);
					if(k+a[i]<=m) upd(G[k+a[i]],g[lst][j-a[i]][k]);
					if(a[i]>k) upd(gx[i][j],v);
				}
			}else{
				for(int val=1;val<=j;val++){
					ll v=sumk[j-val][val-1]*p[i]%mod; 
					upd(gx[i][j],v);
					upd(G[0],v);
				}
				for(int k=0;k<=m;k++){
					if(k>0) upd(G[k],sumjpk[j-1][k-1]);
					if(k<m) upd(G[k],sumjmk[j-1][k+1]);
				}
			}
		}
	}
	ll ans=0;
	for(int i=0;i<=n;i++){
		for(int ls=0;ls<=m;ls++) upd(ans,fx[i][ls]*gx[i+1][m-ls]%mod);
	}
	cout<<ans<<"\n";
}
```
