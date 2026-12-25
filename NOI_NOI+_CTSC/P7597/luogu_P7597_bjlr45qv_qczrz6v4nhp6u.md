似乎比大家的解法麻烦一些，但是是本质相同的。

### Solution

首先求出所有点的深度。

我们考虑拎出一个叶子，然后问所有点到它的距离。这样我们就知道这个叶子到根上的所有点，以及把叶子到根这条路径删掉后分裂形成的子树，然后可以递归算。

然后你发现它会被菊花卡到 $O(n^2)$。

我们考虑套用 dsu on tree 那套理论，先算轻儿子，然后你就知道重儿子子树的点集了。但是我们不知道重儿子咋办？？？

~~经过实验发现~~ 交互库不自适应，我们可以随机一个儿子当作重儿子执行上述过程。实际表现十分优秀，可以通过。

不太会证明这个东西的复杂度，不过好像卡不掉。

### Code

```cpp
#include<bits/stdc++.h>
using namespace std;
using ui=unsigned int;
using ll=long long;
using ull=unsigned long long;
using i128=__int128;
using u128=__uint128_t;
using pii=pair<int,int>;
#define fi first
#define se second
constexpr int N=5005;
mt19937 gen(chrono::steady_clock::now().time_since_epoch().count());
int n,dep[N],dis[N],fa[N];
bool vis[N][N];
vector<int> vec;
void solve(int rt,vector<int> &vec){
	if(vec.size()==1)return;
	int maxd=0;
	vector<int> leaf;
	for(auto &o:vec)
		maxd=max(maxd,dep[o]);
	for(auto &o:vec)
		if(dep[o]==maxd)
			leaf.emplace_back(o);
	uniform_int_distribution<> rnd(0,(int)leaf.size()-1);
	int p=leaf[rnd(gen)];
	vector<int> path(maxd+1);
	vector<vector<int> > son(maxd),all(maxd);
	for(auto &o:vec){
		cout<<"? 1 "<<p<<' '<<o<<endl;
		cin>>dis[o];
		if(dis[o]+dep[o]==dep[p])
			path[dep[o]-dep[rt]]=o;
	}
	for(int i=1;i<=maxd;i++)
		fa[path[i]]=path[i-1];
	for(auto &o:vec){
		if(dis[o]+dep[o]==dep[p]+2)
			son[dep[o]-dep[rt]-1].emplace_back(o),fa[o]=path[dep[o]-dep[rt]-1];
		if(dis[o]+dep[o]!=dep[p])
			all[dep[o]-dep[rt]-((dis[o]+dep[o]-dep[p])>>1)].emplace_back(o);
	}
	vector<int> tr;
	for(int i=0;i<maxd;i++){
		if(!son[i].size())continue;
		shuffle(son[i].begin(),son[i].end(),gen);
		for(int j=1;j<(int)son[i].size();j++){
			cout<<"? 2 "<<son[i][j]<<endl;
			int siz;cin>>siz;
			tr.resize(siz);
			for(int k=0;k<siz;k++)
				cin>>tr[k],vis[rt][tr[k]]=1;
			solve(son[i][j],tr);
		}
		tr.clear();
		for(auto &o:all[i])
			if(!vis[rt][o])
				tr.emplace_back(o);
		solve(son[i][0],tr);
	}
}
int main(){
//	ios::sync_with_stdio(false);
//	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cout<<"? 1 "<<1<<' '<<i<<endl;
		cin>>dep[i];
	}
	for(int i=1;i<=n;i++)vec.emplace_back(i);
	solve(1,vec);
	cout<<"! ";
	for(int i=2;i<=n;i++)cout<<fa[i]<<' ';
	cout<<endl;
	return 0;
}
```
