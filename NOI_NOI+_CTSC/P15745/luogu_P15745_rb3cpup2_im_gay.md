先按 $i \to F(i)$ 建图，则变成了一个内向基环树森林。

则 $x \to y$ 意味着 $G(x) \to G(y)$ 也要存在。

分别处理每棵内向基环树，对环上单个结点所在树先 dp。

设 $f_{u,x}$ 表示以 $u$ 为根的子树映射方案数，其中 $G(u)=x$。有

$$f_{u,x} = \prod\limits_{v \in \text{children}(u)} \Bigl( \sum\limits_{y \in \text{in}(x)} f_{v,y} \Bigr)$$

这里 $\text{children}(x)$ 表示 $x$ 在树上的儿子集合，$\text{in}(x)$ 表示 $x$ 的原像集合，也即 $F^{-1}(x)$。

为了做到 $\mathcal O(N^2)$ 复杂度，我们可以把 $f_{v,y}$ 累加到 $g_{v,F(y)}$ 上，有

$$f_{u,x} = \prod\limits_{v \in \text{children}(u)} g_{v,x}$$

处理完树内情况，考虑环上结点的映射。一个长度为 $P$ 的环能映射到一个长度为 $Q$ 的环，当且仅当 $Q \mid P$。

于是对于一个环 $C= \{c_1,c_2,\dots,c_P\}$，我们可以枚举 $G(c_1)=d_1$ 满足 $d_1$ 在环上，且所在环的长度整除 $P$。贡献是

$$\prod\limits_{i=1}^P f_{c_i,G(c_i)}$$

这部分复杂度也是 $\mathcal O(N^2)$ 的，于是我们做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=5005,p=998244353;
int n,a[N],f[N][N],g[N][N];
int deg[N],len[N];
bitset<N>cyc,vis;
vector<int>e[N];
vector<vector<int>>cycle;

signed main(){
	cin.tie(0)->sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		cyc[i]=1;
		deg[a[i]]++;
	}
	queue<int>q;
	vector<int>ord;
	for(int i=1;i<=n;i++)
		if(deg[i]==0)q.push(i);
	while(!q.empty()){
		int u=q.front();q.pop();
		cyc[u]=0;ord.push_back(u);
		if(!(--deg[a[u]]))
			q.push(a[u]);
	}
	for(int i=1;i<=n;i++)
		if(!cyc[i])e[a[i]].push_back(i);
		else ord.push_back(i);
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++)
			f[i][j]=1;
	for(int u:ord){
		for(int v:e[u])
			for(int i=1;i<=n;i++)
				f[u][i]=1ll*f[u][i]*g[v][i]%p;
		for(int i=1;i<=n;i++){
			g[u][a[i]]+=f[u][i];
			if(g[u][a[i]]>=p)g[u][a[i]]-=p;
		}
	}
	for(int i=1,x,L;i<=n;i++)if(cyc[i]&&!vis[i]){
		x=i;vector<int>C;
		while(!vis[x]){
			vis[x]=1;
			C.push_back(x);
			x=a[x];
		}
		L=C.size();
		cycle.push_back(C);
		for(int x:C)len[x]=L;
	}
	long long ans=1;
	int L,tmp;
	for(auto&C:cycle){
		L=C.size();tmp=0;
		for(int G=1,y;G<=n;G++)if(cyc[G]&&L%len[G]==0){
			y=G;long long o=1;
			for(int k=0;k<L;k++){
				o=o*f[C[k]][y]%p;
				y=a[y];
			}
			tmp+=o;
			if(tmp>=p)tmp-=p;
		}
		(ans*=tmp)%=p;
	}
	cout<<ans;
}
```
