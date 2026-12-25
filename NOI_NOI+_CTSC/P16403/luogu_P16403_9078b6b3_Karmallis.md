::::info[失败的人生是怎么样的？]
赛时花了 2h 以为输法很简单在糖糖大分讨，当然没有任何结果；

最后 15min 想出了结论，但是没有调出来...
::::

我们手玩一下，会发现不能到达的情况是形似如下一种**没有干扰的**棍状物：

![](https://cdn.luogu.com.cn/upload/image_hosting/lszp5d48.png)

它由一些十字形的子结构组成，然后直接搜就完事了。

::::success[丑陋的代码]
```cpp
#include<bits/stdc++.h>
using namespace std;mt19937_64 rnd(time(0));using uint=unsigned int;using ll=long long;using ull=unsigned long long;
#define lowbit(x) ((x)&-(x))

constexpr int N=1e5+9;
int n,xk,yk;
int cnt[4];
map<int,int> axc[4];
set<int> axp[4];
map<int,map<int,bool>> g;
constexpr int U=0,D=1,L=2,R=3;
constexpr pair<int,int> mvo[4]={{0,1},{0,-1},{-1,0},{1,0}},rvo[4]={{1,1},{1,-1},{-1,1},{-1,-1}};
int xl,xr,yu,yd;
map<int,map<int,bool>> vis;

vector<pair<int,int>> fss; //found sub - structure

bool issub(int x,int y){
	return g[x][y]&&g[x+1][y]&&g[x-1][y]&&g[x][y-1]&&g[x][y+1];
}

int dirx,diry;

void dfs(int x,int y){
	xl=min(xl,x-1);
	xr=max(xr,x+1);
	yu=max(yu,y+1);
	yd=min(yd,y-1);
	vis[x][y]=1;
	fss.emplace_back(x,y);
	for(auto [dx,dy]:rvo){
		auto [tx,ty]=make_pair(x+dx,y+dy);
		if(dirx){
			if(abs(dx+dy)!=abs(dirx+diry)) continue;
		}
		if(issub(tx,ty)&&!vis[tx][ty]){
			if(!dirx) dirx=dx,diry=dy;
			dfs(tx,ty);
		}
	}
}

constexpr int pack(int x,int y){
	return x<<16|y;
}

void solve(){
	cin>>n>>xk>>yk;
	g[0][0]=1;
	for(int i=1,x,y;i<=n;i++){
		cin>>x>>y;
		x-=xk,y-=yk; //tie king to 0
		g[x][y]=1;
		if(!x||!y){
			if(!x){
				if(y>0){
					cnt[U]++;
					axc[U][y]++;
					axp[U].insert(y);
				}
				else{
					cnt[D]++;
					axc[D][y]++;
					axp[D].insert(y);
				}
			}
			else{
				if(x>0){
					cnt[R]++;
					axc[R][x]++;
					axp[R].insert(x);
				}
				else{
					cnt[L]++;
					axc[L][x]++;
					axp[L].insert(x);
				}
			}
		}
		else{
			switch(pack(x>0,y>0)){
				case pack(1,1):{
					axc[R][x]++;
					axc[U][y]++;
					break;
				}
				case pack(0,1):{
					axc[L][x]++;
					axc[U][y]++;
					break;
				}
				case pack(0,0):{
					axc[L][x]++;
					axc[D][y]++;
					break;
				}
				case pack(1,0):{
					axc[R][x]++;
					axc[D][y]++;
					break;
				}
			}
		}
	}
	if(!(cnt[0]||cnt[1]||cnt[2]||cnt[3])) goto FAIL;
	for(auto [dx,dy]:mvo){
		auto [tx,ty]=make_pair(dx,dy);
		if(issub(tx,ty)&&!vis[tx][ty]){
			dfs(tx,ty);
			break;
		}
	}
	for(auto [x,y]:fss){
		g[x][y]=0;
		g[x-1][y]=0;
		g[x+1][y]=0;
		g[x][y-1]=0;
		g[x][y+1]=0;
	}
	for(auto& [x,r]:g){
		for(auto& [y,k]:r){
			if(k){
				if(y>=yd&&y<=yu) goto SUCC;
				if(x>=xl&&x<=xr) goto SUCC;
			}
		}
	}	goto FAIL;
	if(0){
		SUCC:
		cout<<"YES\n";
	}
	if(0){
		FAIL:
		cout<<"NO\n";
	}
	xl=xr=yu=yd=0;
	dirx=0,diry=0;
	fss.clear();
	g.clear();
	vis.clear();
	for(int i=0;i<4;i++){
		cnt[i]=0;
		axc[i].clear();
		axp[i].clear();
	}
}

signed main(){
	cin.tie(0)->sync_with_stdio(0);
	int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```

::::
