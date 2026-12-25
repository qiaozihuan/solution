经典构建一颗树的交互，这种题我们一般是要求出每个点的深度，然后按照深度分层加入。

本题中，我们先以 $1$ 为根，然后剩下所有点按照深度排序。依次加入，这样子保证新加入的点一定是当前联通块的一个叶子节点。于是我们需要找到这个点 $x$ 连向哪个点，可以使用边分治，找到一条边 $(u,v)$ 使得其两侧联通块大小尽量接近，然后 $(u,v,x)$ 即可得到 $x$ 是在哪个联通块之中，递归下去即可。这是一个边分治的过程，由于这是一颗二叉树，所以边分治的复杂度是对的。

第一次排序需要花费 $O(n\log n)$ 次，第二次单点加入是 $O(\log n)$，加入 $n-1$ 个点是 $O(n\log n)$ 次。

所以总的次数是 $O(n\log n)$ 次。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
typedef vector<int> vi;
const int maxn=600;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
int n,fa[maxn],vis[maxn],p[maxn],sz[maxn],core,siz; 
vi G[maxn],nS,vec; int deta;
int query(int x,int y,int z){
	cout<<"? "<<x<<" "<<y<<" "<<z<<endl;
	fflush(stdout); int X; cin>>X; return X;
} 
bool cmp(int x,int y){ return (query(1,x,y)==1); }
void dfs(int u){
	vis[u]=1; sz[u]=1;
	for(auto v:G[u]){
		if(vis[v]) continue;
		fa[v]=u; dfs(v); sz[u]+=sz[v];
	}
	if(abs(2*sz[u]-siz)<deta) core=u,deta=abs(2*sz[u]-siz);
}
void find(int u){
	vis[u]=2;
	for(auto v:G[u]){
		if(vis[v]||v==fa[u]) continue;
		find(v);
	}
}
void ins(int u,vi S){
	if(S.size()==1){ G[S.back()].pb(u); G[u].pb(S.back()); return ; }
	for(auto z:S) vis[z]=sz[z]=fa[z]=0; 
	siz=S.size(); deta=600; core=0;
	dfs(S.front()); assert(core);
	for(auto z:S) vis[z]=0;
	find(core); int z=query(u,core,fa[core]);
	nS.clear();
	if(z==1){
		for(auto v:S) 
			if(vis[v]==2) nS.pb(v);
	}else{
		for(auto v:S) 
			if(vis[v]!=2) nS.pb(v);
	}
	ins(u,nS);
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n;
	if(n==2){
		cout<<"!"<<endl;
		cout<<1<<" "<<2<<endl;
		return 0;
	}
	for(int i=1;i<=n-1;i++) p[i]=i+1;
	sort(p+1,p+n,cmp); vec.pb(1);
	for(int i=1;i<=n-1;i++) ins(p[i],vec),vec.pb(p[i]);
	cout<<"!"<<endl;
	for(int u=1;u<=n;u++)
		for(auto v:G[u])
			if(u<v) cout<<u<<" "<<v<<endl;
	return 0;
}
```
