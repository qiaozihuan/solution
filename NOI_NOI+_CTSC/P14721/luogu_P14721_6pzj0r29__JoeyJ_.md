先从一些特殊情况开始手玩，如果叶子上没有放 kapybara，那么它的父亲一定要放，不然可以直接操作这个叶子。而且一个父亲只能有一个这样的儿子。

然后对于高度为 $2$ 的节点，如果没有 kapybara，那么其所有儿子肯定都有 kapybara，要用的时候随时调用一下即可。

因此可以看出，没有 kapybara 的点一定存在一种和有 kapybara 的点匹配的方式，即每个 kapybara 的管辖范围是一个点或一条边，管辖范围两两不交。这也是好理解的，如果管辖范围有 $3$ 个点，可以先操作到链的一段，然后随即操作另一端，那么就倒闭了。

方便起见强制一个点尽量和自己的儿子匹配，否则再尝试和父亲匹配。那么就可以直接树上背包 DP，时间复杂度 $O(n^2)$。

```cpp
#include<bits/stdc++.h>

using namespace std;

using ll=long long;
const int N=6e3+9;
const int mod=998244353;

inline void AddAs(int &x,int y){if((x+=y)>=mod) x-=mod;}
inline void SubAs(int &x,int y){if((x-=y)<0) x+=mod;}
inline void MulAs(int &x,int y){x=1ll*x*y%mod;}
inline int Add(int x,int y){if((x+=y)>=mod) x-=mod;return x;}
inline int Sub(int x,int y){if((x-=y)<0) x+=mod;return x;}
inline int Mul(int x,int y){return 1ll*x*y%mod;}
inline int QPow(int x,int y){
	int res=1;
	while(y){
		if(y&1) MulAs(res,x);
		MulAs(x,x);
		y>>=1;
	}
	return res;
}
inline int Inv(int x){return QPow(x,mod-2);}

vector<int> e[N];
int fa[N],siz[N],f[N][N][2][2],g[N][2][2];
inline void DFS(int x){
	siz[x]=1;
	f[x][1][1][0]=f[x][0][0][0]=1;
	for(int y:e[x]){
		if(y==fa[x]) continue ;
		fa[y]=x;
		DFS(y);
		for(int i=0;i<=siz[x];i++){
			for(int j=0;j<=siz[y];j++){
				for(int p:{0,1}){
					for(int q:{0,1}){
						AddAs(g[i+j][p][1],Mul(f[x][i][p][1],f[y][j][q][1]));
						AddAs(g[i+j][p][0],Mul(f[x][i][p][0],f[y][j][q][1]));
						if(q) AddAs(g[i+j][p][1],Mul(f[x][i][p][1],f[y][j][q][0]));
						if(p^q) AddAs(g[i+j][p][1],Mul(f[x][i][p][0],f[y][j][q][0]));
						else if(p|q) AddAs(g[i+j][p][0],Mul(f[x][i][p][0],f[y][j][q][0]));
					}
				}
			}
		}
		siz[x]+=siz[y];
		for(int i=0;i<=siz[x];i++){
			for(int p:{0,1}){
				for(int q:{0,1}){
					f[x][i][p][q]=g[i][p][q];
					g[i][p][q]=0;
				}
			}
		}
	}
}

vector<int> solve(int n,vector<int> u,vector<int> v){
	for(int i=0;i<n-1;i++){
		e[u[i]].push_back(v[i]);
		e[v[i]].push_back(u[i]);
	}

	DFS(0);
	vector<int> ans(n+1,0);
	for(int i=0;i<=n;i++){
		for(int p:{0,1}) for(int q:{0,1}) if(p|q) AddAs(ans[i],f[0][i][p][q]);
	}

	return ans;
}

signed main(){
	int n;
	cin>>n;
	vector<int> u(n-1,0),v(n-1,0);
	for(int i=0;i<n-1;i++) cin>>u[i]>>v[i];

	vector<int> ans=solve(n,u,v);

	for(int x:ans) cout<<x<<' ';cout<<endl;

	return 0;
}
```
