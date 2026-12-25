# Solution

考虑用 Kruskal 求 MST 的过程。

如果当前要加入的边是所有边中**严格最小的**，那么加入它必定是不劣的，这时候就只有一种情况。

我们只需要处理目前有很多并列最小的情况。注意到这些边全部加入会对图产生一定实质性的改变（把若干个不连通的连通块变成联通的）。那么假设当前所有权值为 $w$ 的边可以合并连通块 $S_1$，$S_2$，$\dots$，$S_k$，我们必定选择了 $k-1$ 条边，且恰好合并了 $k$ 个连通块。（森林的情况类似）

接下来的思路就很明朗了：每次合并的连通块缩成一个点，然后对当且合并的连通块使用矩阵树定理。

下面分析复杂度。如果我们对于一个 $k$ 阶矩阵使用了矩阵树定理，那么必定会消失 $k$ 个连通块。因此有：

$$
\sum k_i = n-1
$$

而辗转相除求行列式的复杂度为 $O(n^3)$，所以总的操作次数为：

$$
\sum k_i^3 \le (\sum k_i)^3 = O(n^3)
$$

代码：

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100+10,MOD=31011;
struct Matrix {int n,a[MAXN][MAXN];};
int det(Matrix A) {
	int mul=1; int n=A.n;
	ffor(i,1,n) ffor(j,1,n) A.a[i][j]=(A.a[i][j]%MOD+MOD)%MOD;
	ffor(i,1,n) {
		if(!A.a[i][i]) {
			ffor(j,i+1,n) if(A.a[j][i]) {swap(A.a[i],A.a[j]);break ;}
			if(!A.a[i][i]) return 0;	
		}
		ffor(j,i+1,n) {
			int val1=A.a[i][i],val2=A.a[j][i];
			while(val1&&val2) {
				if(val1>=val2) {
					ffor(k,i,n) A.a[i][k]=((A.a[i][k]-A.a[j][k]*(val1/val2))%MOD+MOD)%MOD;
					val1%=val2;
				}
				else {
					ffor(k,i,n) A.a[j][k]=((A.a[j][k]-A.a[i][k]*(val2/val1))%MOD+MOD)%MOD;
					val2%=val1;	
				}
			}
			if(val2) mul=-mul,swap(A.a[i],A.a[j]);
		}
	}
	ffor(i,1,n) mul=mul*A.a[i][i]%MOD;
	return (mul+MOD)%MOD;
}
vector<int> T[MAXN];
int ans=1,n,m,tot,fa[MAXN],flg[MAXN],id[MAXN];
int find(int k) {return (fa[k]==k)?k:(fa[k]=find(fa[k]));}
map<int,vector<pair<int,int>>> mp;
vector<int> vec;
void dfs(int u) {
	vec.push_back(u),id[u]=++tot;	
	for(auto v:T[u]) if(!id[v]) dfs(v);
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m; ffor(i,1,n) fa[i]=i;
	ffor(i,1,m) {int u,v,w;cin>>u>>v>>w,mp[w].push_back({u,v});}
	for(auto pr:mp) {
		auto vc=pr.second; tot=0;
		ffor(i,1,n) flg[i]=0,T[i].clear(),id[i]=0;
		for(auto Pr:vc) {
			int u=find(Pr.first),v=find(Pr.second);
			if(u!=v) T[u].push_back(v),T[v].push_back(u),flg[u]=flg[v]=1;
		}
		ffor(i,1,n) {
			if(flg[i]&&!id[i]) {
				tot=0,vec.clear(),dfs(i);
				Matrix mat;
				mat.n=vec.size()-1; ffor(i,1,mat.n) ffor(j,1,mat.n) mat.a[i][j]=0;
				for(auto u:vec) for(auto v:T[u]) mat.a[id[u]][id[u]]++,mat.a[id[u]][id[v]]--;
				ans=ans*det(mat)%MOD;
			}
		}
		for(auto Pr:vc) fa[find(Pr.first)]=find(Pr.second);
	}
	int cnt=0;
	ffor(i,1,n) cnt+=(find(i)==i);
	cout<<(cnt==1)*ans;
	return 0;
}
```
