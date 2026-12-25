首先最优策略肯定是通过探索先区分当前是哪一个或一部分起点。  
再以此为基础走最所有“无风险”（在所有当前可能的起点中不会碰到炸弹）可到的点。  
发现这个东西就是划分等价类。  
每次把一个块内的起点跑一遍能“无风险”到达的所有位置，记录每个起点“无风险”可获得的地图信息，压成 hash 值（可以自然溢出），然后通过 hash 值判断是否可以划分。

发现只需要判 $S$ 次即可。  
`solve` 最多执行 $S$ 次，每次内部均摊 $nmS$，总复杂度就是 $O(nmS^2)$。  
~~发现这个和快排有点像，随机情况下应该跑的很快。~~
```cpp
//还好我看过【布丁】、【猜数】
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define mod 998244353ll
int n,m,N;
char mp[402][402];
int mov[4][2]={{-1,0},{1,0},{0,-1},{0,1}};
int lk[8][2]={{-1,-1},{-1,0},{-1,1},{0,-1},{0,1},{1,-1},{1,0},{1,1}};
struct node{
	int x,y;
};
node sw[61];
bool v[61];
unsigned long long ha[61];
int vis[810][810];
vector<int> ls;
int coin[61];
int ans;
static inline void dfs(int x,int y){//把每个起点走过的地图信息压成 hash 值
	if(vis[x+405][y+405])return;
	vis[x+405][y+405]=1;
	for(int i:ls){//与下面的相同，只遍历块内起点，所有块均摊下来 O(nmS)
		int nx=sw[i].x+x,ny=sw[i].y+y;
		if(mp[nx][ny]=='o')coin[i]++;
	}
	for(int i:ls){
		for(int j=0;j<8;j++){
			int nx=sw[i].x+x+lk[j][0],ny=sw[i].y+y+lk[j][1];
			ha[i]*=10007;
			ha[i]+=((mp[nx][ny]=='X' || mp[nx][ny]=='S')?'.':mp[nx][ny]);
		}
	}
	for(int i=0;i<4;i++){
		bool sf=1;
		for(int j:ls){//判断最坏情况是否能走
			int nx=sw[j].x+x+mov[i][0],ny=sw[j].y+y+mov[i][1];
			if(mp[nx][ny]=='#' || mp[nx][ny]=='X'){
				sf=0;
				break;
			}
		}
		if(sf){
			dfs(x+mov[i][0],y+mov[i][1]);
		}
	}
}
void check(){
	memset(coin,0,sizeof coin);
	memset(vis,0,sizeof vis);
	ls.clear();
	for(int i=1;i<=N;i++)if(v[i])ha[i]=0,ls.push_back(i);//哪些是块内起点
	dfs(0,0);
}
vector<vector<int>> block;
vector<vector<int>> out;
bool viss[61];
void solve(){//当前轮细分等价类
	
	for(vector<int> &x:block){
		memset(v,0,sizeof v);
		for(int i:x)v[i]=1;//哪些是块内起点
		check();
		bool sf=1;
		for(int i=1;i<x.size();i++){
			sf&=(ha[x[i]]==ha[x[i-1]]);
		}
		if(sf){
			for(int i:x)viss[i]=1;
			out.push_back(x);
		}
	}
	memset(v,0,sizeof v);//这里用作合并时的信息记录
	block.clear();
	for(int i=1;i<=N;i++){
		if(v[i] || viss[i])continue;
		block.push_back(vector<int>());
		for(int j=1;j<=N;j++){
			if(v[j])continue;
			if(ha[i]==ha[j]){
				block[block.size()-1].push_back(j);
				v[j]=1;
			}
		}
	}

}
signed main(){
	ans=INT_MAX;
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>mp[i][j];
			if(mp[i][j]=='S')sw[++N]={i,j};
		}
	}
	block.push_back(vector<int>());
	for(int i=1;i<=N;i++){
		block[0].push_back(i);
	}
	int os=0;
	for(int i=1;i<=N;i++){
		if(block.size()==os)break;
		os=block.size();
		solve();
	}
	for(vector<int> &x:out){
		memset(v,0,sizeof v);
		for(int i:x)v[i]=1;
		check();
		for(int i:x)ans=min(ans,coin[i]);
	}cout<<ans;
	return 0;
} 
```
