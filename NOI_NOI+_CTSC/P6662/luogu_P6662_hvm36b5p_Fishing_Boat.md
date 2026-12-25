## subtask #1 ##
直接暴搜。
## subtask #2 ##
设 $dp_{i,j}$ 表示正好用了 $i$ 种颜色且状态为 $j$ 的方案数，记录哪些点可以选择同一种颜色。答案即为
$$ \sum\limits_{i=1}^nC_{k}^{i}\times dp_{i,2^n-1} $$
时间复杂度 $O(n\times3^n)$。
### 代码 ###
```cpp
const int P(1e9+7);

int Pow(int x,int k){
	int res=1;
	while(k){
		if(k&1) res=res*x%P;
		x=x*x%P;
		k>>=1;
	}
	return res;
}

void add(int &x,int y){
	x=(x+y)%P;
}
struct subtask1{
	int C(int x,int y){
		if(x<y) return 0;
		int res=1;
		for(int i=1;i<=y;i++){
			res=res*(x-i+1)%P*Pow(i,P-2)%P;
		}
		return res;
	} 
	bool vis[20][20],check[1<<15|1];
	int dp[20][1<<15|1];
	void solve(){
		for(int i=1;i<=m;i++){
			int x,y;cin>>x>>y;
			vis[x][y]=vis[y][x]=1;
		}
		for(int i=0;i<(1<<n);i++){
			check[i]=1;
			for(int j=1;j<=n;j++){
				if(!(i&(1<<j-1))) continue;
				for(int k=1;k<=n;k++){
					if(!(i&(1<<k-1))) continue;
					if(vis[j][k]) check[i]=0;
				}
			}
		}
		dp[0][0]=1;
		for(int i=1;i<=n;i++){
			for(int j=1;j<(1<<n);j++){
				for(int k=j;k;k=(k-1)&j){// 注意不能为空集，因为 dp 的定义是正好用了 i 种颜色
					if(check[k]) add(dp[i][j],dp[i-1][j^k]);
				}
			}
		}
		while(t--){
			int x,res=0;cin>>x;
			for(int i=1;i<=n;i++){
				add(res,C(x,i)*dp[i][(1<<n)-1]%P);
			}
			cout<<res<<'\n';
		}
	}
}sub1;

```
## subtask #3 ##
枚举每一对小孩玩具是否相同，然后进行简单容斥，即奇加偶减。可以使用可撤销并查集来维护，假设共有 $x$ 种方案使得最终有 $y$ 对小孩玩具相同，则对答案的贡献是
$$(-1)^y\times x\times k^{n-x+1}$$
时间复杂度 $O(m\times 2^m)$。
### 代码 ###
```cpp
struct subtask2{
	struct edge{
		int u,v;
	}e[30];
	int fa[100005],cnt[100005];
	int get(int x){
		if(x==fa[x]) return x;
		return get(fa[x]);
	}
	void dfs(int dep,int x,int op){// 这里的 x 指的是形成的联通块数
		if(dep==m+1){
			cnt[x]+=op;
			return ;
		}
		int u=get(e[dep].u),v=get(e[dep].v);
		if(u==v) return ;
		dfs(dep+1,x,op);
		fa[u]=v;
		dfs(dep+1,x-1,-op);
		fa[u]=u;
	}
	void solve(){
		for(int i=1;i<=m;i++){
			cin>>e[i].u>>e[i].v;
		}
		for(int i=1;i<=n;i++){
			fa[i]=i;
		}
		dfs(1,n,1);
		while(t--){
			int x,res=0;cin>>x;
			for(int i=0;i<=min(n,m);i++){
				add(res,cnt[n-i]*Pow(x,n-i)%P);
			}
			cout<<(res+P)%P<<'\n';
		}
	}
}sub2;
```
## subtask #4 ##
容易发现图变成了许多相互独立的环。设 $f_i$ 表示一个大小为 $i$  的环方案数。则 
$$f_1=k,f_2=k\times (k-1),f_3=k\times(k-1)\times(k-2)$$
自第 $4$ 项以后，
$$f_i=(k-2)\times f_{i-1}+(k-1)\times f_{i-2}$$
这是一个经典的小奥问题，可以理解为新加入一个点，若与其相邻的两个同色，则可以将这两个点看作一个点，从而形成一个环，而新加入的点共有 $k-1$ 种选择，若与其相邻的两个点不同色，则可以直接看作一个环，新加入的点共有 $k-2$ 种选择。

这样就可以做到 $O(nz)$，当然这里还可以优化，不过已经足以通过本题了。
###
```cpp
struct subtask3{
	vector <int> G[100005];
	int tot,sz,f[100005];
	bool vis[100005];
	vector <int> v;
	void dfs(int u){
		sz++;vis[u]=1;
		for(int v:G[u]){
			if(!vis[v]) dfs(v);
		}
	}
	void solve(){
		for(int i=1;i<=m;i++){
			int u,v;cin>>u>>v;
			G[u].push_back(v);
			G[v].push_back(u);
		}
		for(int i=1;i<=n;i++){
			if(!vis[i]){
				sz=0;	
				dfs(i);
				v.push_back(sz);
			}
		}
		while(t--){
			int x,res=1;cin>>x;
			f[1]=x;f[2]=x*(x-1)%P;f[3]=x*(x-1)%P*(x-2)%P;
			for(int i=4;i<=n;i++){
				f[i]=((x-1)*f[i-2]%P+(x-2)*f[i-1]%P)%P;
			}
			for(int i:v){
				res=res*f[i]%P;
			}
			cout<<res<<'\n';
		}
	}
}sub3;
```
