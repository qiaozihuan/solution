我们可以先预处理出不翻转时每个白棋是活棋还是死棋，然后直接分类讨论。

黑棋翻转成白棋：

1. 如果这颗黑棋周围没有气，并且周围没有活的白棋，那么这颗黑棋翻转后就是死棋，答案加一。
2. 如果这颗黑棋周围有气，或者周围有活的白棋，那么这颗黑棋翻转后就是活棋，同时，会让和它相邻且原先是死棋的白棋连通块也变成活棋。答案减去变成活棋的白棋连通块大小。但是一个白棋连通块可能有多个白棋与这颗黑棋相邻，记得判重。

白棋翻转成黑棋：

1. 如果这颗白棋本来是死棋，那么翻转后答案减一。
2. 如果这颗白棋本来是活棋，那么需要计算在翻转后有多少原先是活棋的白棋成了死棋。显然这就是求删除一个点后其他白棋与空地是否连通，其实就是求割点。具体的，在空地和白棋之间建边，再建一个超级源点连向所有空地，从超级源点出发跑 tarjan 求割点，对每个割点统计割掉的子树大小即可。

**温馨提示：过样例但提交 WA 时建议好好看看有啥该清空的没清空。**

代码其实很好写，建议自己写，别看我的了（太丑了）。

```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef unsigned long long ull;
mt19937 rnd(time(0));
const int mod=1e9+7;
int dfn[1000010];
int low[1000010];
int tot;
vector<int> s[1000010];
vector<int> g[1000010];
int cut[1000010];
int sz[1000010];
void tarjan(int x,int fa){
	cut[x]=0;
	dfn[x]=++tot;
	low[x]=dfn[x];
	sz[x]=1;
	for(int i=0;i<g[x].size();i++){
		int y=g[x][i];
		if(y==fa){
			continue;
		}
		if(dfn[y]){
			low[x]=min(low[x],dfn[y]);
		}
		else{
			tarjan(y,x);
			sz[x]+=sz[y];
			low[x]=min(low[x],low[y]);
			if(dfn[x]<=low[y]){
				cut[x]+=sz[y];
			}
		}
	}
}
int qi[1000010];
int sqi[1000010];
int vis[1000010];
int sm[1000010];
int now;
void dfs(int x){
	vis[x]=now;
	sqi[now]+=qi[x];
	sm[now]++;
	for(int i=0;i<s[x].size();i++){
		int y=s[x][i];
		if(vis[y])	continue;
		dfs(y);
	}
}
string a[1010];
bool life[1010][1010];
int xx[5]={0,1,-1,0, 0};
int yy[5]={0,0, 0,1,-1};
int n;
inline int gt(int x,int y){
	return (x-1)*n+y;
}
ll ksm[1000010];
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin>>t;
	ksm[0]=1;
	for(int i=1;i<=1000000;i++){
		ksm[i]=ksm[i-1]*((ll)1e6+7)%mod;
	}
	while(t--){
		cin>>n;
		for(int i=1;i<=n*n+1;i++){
			s[i].clear();
			g[i].clear();
			dfn[i]=0;
			qi[i]=0;
			sqi[i]=0;
			vis[i]=0;
			sm[i]=0;
			sz[i]=0;
		}
		for(int i=1;i<=n;i++){
			cin>>a[i];
			a[i]=" "+a[i];
		}
		ll fw=0;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				if(a[i][j]=='o'){
					int bh=gt(i,j);
					for(int k=1;k<=4;k++){
						int dx=i+xx[k];
						int dy=j+yy[k];
						if(dx<1 || dx>n || dy<1 || dy>n)	continue;
						if(a[dx][dy]=='o'){
							s[bh].push_back(gt(dx,dy));
							g[bh].push_back(gt(dx,dy));
						}
						if(a[dx][dy]=='.'){
							g[bh].push_back(gt(dx,dy));
							g[gt(dx,dy)].push_back(bh);
							qi[bh]++;
						}
					}
				}
				if(a[i][j]=='x'){
					for(int k=1;k<=4;k++){
						int dx=i+xx[k];
						int dy=j+yy[k];
						if(dx<1 || dx>n || dy<1 || dy>n)	continue;
						if(a[dx][dy]=='.'){
							qi[gt(i,j)]++;
						}
					}
				}
				if(a[i][j]!='.'){
					fw++;
				}
				else{
					g[n*n+1].push_back(gt(i,j));
					g[gt(i,j)].push_back(n*n+1);
				}
			}
		}
		now=0;
		for(int i=1;i<=n*n;i++){
			if(vis[i]==0){
				now++;
				dfs(i);
			}
		}
		tot=0;
		tarjan(n*n+1,n*n+1);
		
		ll wlife=0;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				life[i][j]=(sqi[vis[gt(i,j)]] || qi[gt(i,j)]);
				wlife+=(life[i][j]==0 && a[i][j]=='o');
			}
		}
		ll ans=0;
		int cnt=0;
		for(int i=1;i<=n;i++){
			for(int j=1;j<=n;j++){
				int bh=gt(i,j);
				ll nlife=wlife;
				if(a[i][j]=='o'){
					if(life[i][j]==0){
						nlife--;
					}
					else{
						nlife+=cut[bh];
					}
				}
				if(a[i][j]=='x'){
					set<int> su,de;
					for(int k=1;k<=4;k++){
						int dx=i+xx[k];
						int dy=j+yy[k];
						if(dx<1 || dx>n || dy<1 || dy>n)	continue;
						if(a[dx][dy]=='o'){
							if(life[dx][dy]){
								su.insert(vis[gt(dx,dy)]);
							}
							else{
								de.insert(vis[gt(dx,dy)]);
							}
						}
					}
					if(su.empty()){
						if(life[i][j]==0){
							nlife++;
						}
						else{
							for(auto it=de.begin();it!=de.end();it++){
								nlife-=sm[(*it)];
							}
						}
					}
					else{
						for(auto it=de.begin();it!=de.end();it++){
							nlife-=sm[(*it)];
						}
					}
				}
				if(a[i][j]!='.'){
					cnt++;
					ans+=ksm[fw-cnt]*nlife%mod;
					ans%=mod;
				}
			}
		}
		cout<<ans<<"\n";
	}
return 0;
}
```

~~我联通块个数没清空 WA 了，然后调了一个小时。~~
