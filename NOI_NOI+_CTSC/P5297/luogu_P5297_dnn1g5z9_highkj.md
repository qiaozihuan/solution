# 前言
这是在刷 2-SAT 题单时发现的一道题，一眼就出思路了却调了整整一周，这也说明了对拍的重要性。
# 思路
首先我们知道每一个炮台最多有两种状态，符合 2-SAT 的标准，所以我们只需要想如何建边即可，这里引入一个结论一个草坪最多被不同方向来的两个炮台打中，这个很显然。

首先我们对于每一块草坪进行搜索，并记录下能搜到多少个炮台（下文用 $cnt$ 代替），我们将 $1\sim n\times m$ 定义为竖着放置，$n\times m+1\sim n\times m\times 2$ 定义为横着放置。

注：下面所有的代码片段中 $h$ 存的是最后一步是横着的炮台是第几个被找到的（统称为编号）， $s$ 为最后一步是竖着的炮台的编号，$a$ 存的是第 $i$ 个点的坐标, $A$ 中为从草坪横着搜索到的炮台的编号， $B$ 种为草坪竖向搜索搜到的炮台的编号。
- 当 $cnt$ 为 $0$ 或 $4$ 是这里一定无解，因为要么不会被打到要么会大炮另外的炮台。

```cpp
if(cnt==4||!cnt) {
	puts("IMPOSSIBLE");
	f=1;
	break;
}
```

- 当 $cnt$ 为 $1$ 时，因为只有这一个炮台能打到它，所以它一定是最后一步找到它的方向，这里如果最后一步是横着就将 $x\to x+n\times m$，是竖着则反向建边即可。

```cpp
if(h.size()) v[get(a[0].first,a[0].second)].push_back(p(get(a[0].first,a[0].second)));//判断最后一步是横着还是竖着
else v[p(get(a[0].first,a[0].second))].push_back(get(a[0].first,a[0].second));
```

- 当 $cnt$ 为 $2$ 时，我们可以发现最后会有 $3$ 种情况所以我们对 $3$ 种情况进行讨论即可，如果组合为一个方向（这里的方向将左右统称为一个方向上下也是一个）能找到 $2$ 个一个方向能找到 $0$ 个那么这种情况是无解的，因为相同的方向无论开哪一个都会打到对方，那么只每个方向各找到 $1$ 个的情况了，这里为如果 $i$ 不选最后一步的状态则 $j$ 必须选最后一步的状态，然后再将 $i$ 和 $j$反过来建一条边即可。

```cpp
if(max(A.size(),B.size())==2) {//无解 
	puts("IMPOSSIBLE");
	f=1;
	break;
}
if(h.size()==2) {//最后一步都是竖着 
	v[get(a[0].first,a[0].second)].pb(p(get(a[1].first,a[1].second)));
	v[get(a[1].first,a[1].second)].pb(p(get(a[0].first,a[0].second)));
}else if(s.size()==2) {//最后一步都是横着 
	v[p(get(a[0].first,a[0].second))].pb(get(a[1].first,a[1].second));
	v[p(get(a[1].first,a[1].second))].pb(get(a[0].first,a[0].second));
}else {//最后一步不同 
	if(vv[0]==1||vv[0]==0) {//判断第一个是否为横着 
		v[get(a[0].first,a[0].second)].push_back(get(a[1].first,a[1].second));
		v[p(get(a[1].first,a[1].second))].push_back(p(get(a[0].first,a[0].second)));
	}else {//否则第二个是横着 
		v[get(a[1].first,a[1].second)].push_back(get(a[0].first,a[0].second));
		v[p(get(a[0].first,a[0].second))].push_back(p(get(a[1].first,a[1].second)));
	}
}
```

- 当 $cnt$ 等于 $3$ 是也是比较简单的一种，因为这里必定会从左右或上下两个方向都找到，所以只需要将这两个都选择另一个方向，将最后一个固定为此状态即可。

```cpp
if(A.size()==2) {//判断哪个方向能搜到两个
	for(auto io:A) {//将从同一个方向能搜到的两个点给固定为另一种方向 
		if(vv[io-1]==1||vv[io-1]==0) v[p(get(a[io-1].first,a[io-1].second))].pb(get(a[io-1].first,a[io-1].second));
		else v[get(a[io-1].first,a[io-1].second)].pb(p(get(a[io-1].first,a[io-1].second)));
	} 
	if(vv[B[0]-1]==1||vv[B[0]-1]==0) v[get(a[B[0]-1].first,a[B[0]-1].second)].push_back(p(get(a[B[0]-1].first,a[B[0]-1].second)));//将剩下的一个固定为此方向 
	else v[p(get(a[B[0]-1].first,a[B[0]-1].second))].push_back(get(a[B[0]-1].first,a[B[0]-1].second));
}else {
	for(auto io:B) {//同理 
		if(vv[io-1]==1||vv[io-1]==false) v[p(get(a[io-1].first,a[io-1].second))].pb(get(a[io-1].first,a[io-1].second));
		else  v[get(a[io-1].first,a[io-1].second)].pb(p(get(a[io-1].first,a[io-1].second)));
	}
	if(vv[A[0]-1]==1||vv[A[0]-1]==0) v[get(a[A[0]-1].first,a[A[0]-1].second)].push_back(p(get(a[A[0]-1].first,a[A[0]-1].second)));//同理 
	else v[p(get(a[A[0]-1].first,a[A[0]-1].second))].push_back(get(a[A[0]-1].first,a[A[0]-1].second));
}
```
然后对于草坪连完边了就对于炮台之间进行连边，这里会比草坪简单很多。

- 如果横着能搜到炮台，那么一定竖着即将 $x+n\times m\to x$。
- 如果竖着能搜到炮台，那么一定横着即将 $x\to x+n\times m$。

这个就不放代码了。

然后只需要跑一边模板的 2-SAT 即可，最后如果有解只需要判断对于一个炮台输出横着和竖着连通块编号小的那个即可。

# 完整代码
```cpp
#include <bits/stdc++.h>
using namespace std ;
#define int long long
#define rep(i,x,y) for(int i=x;i<=y;i++)
#define fire signed
#define pb push_back
#define in(x) scanf("%lld",&x)
int t,ttt;
int n,m;
char c[55][55];
vector<pair<int,int>>ss;
vector<pair<int,int>>op;
const int N=1e4+10; 
/*
1~n*m 竖着
1+n*m~2*n*m  横着 
*/
vector<int>v[N];
int get(int i,int j) {return (i-1)*m+j;}
int p(int x) {
	return x+n*m;
}
int dfn[N],low[N],idx;
int is[N],tot,val[N];
stack<int>st;
void tarjan(int x) {
	dfn[x]=low[x]=++idx;
	is[x]=1;
	st.push(x);
	for(auto to:v[x]) {
		if(!dfn[to]) tarjan(to),low[x]=min(low[x],low[to]);
		else if(is[to]) low[x]=min(low[x],dfn[to]);
	}
	if(low[x]==dfn[x]) {
		int p;
		ttt++;
		do{
			p=st.top();
			st.pop();
			is[p]=false;
			val[p]=ttt;
		}while(p!=x);
	}
}
int dx[]={0,0,-1,1};
int dy[]={1,-1,0,0};
int cnt;
vector<pair<int,int>>heng,shu;
vector<pair<int,int>>a,b;
void dfs(int x,int y,int k,int now) {
	if(c[x][y]=='#'||x<1||y<1||x>n||y>m) return;
	if(c[x][y]=='|'||c[x][y]=='-') {
		cnt++;
		if(now==0||now==1) heng.push_back({x,y});
		else shu.push_back({x,y});
		return ;
	}
	if(c[x][y]=='\\') {
		if(k==0) dfs(x+dx[3],y+dy[3],3,now);
		else if(k==1) dfs(x+dx[2],y+dy[2],2,now);
		else if(k==2) dfs(x+dx[1],y+dy[1],1,now);
		else dfs(x+dx[0],y+dy[0],0,now);
		return ;
	}
	if(c[x][y]=='/') {
		if(k==3) dfs(x+dx[1],y+dy[1],1,now);
		else if(k==1) dfs(x+dx[3],y+dy[3],3,now);
		else if(k==2) dfs(x+dx[0],y+dy[0],0,now);
		else if(k==0) dfs(x+dx[2],y+dy[2],2,now);
		return;
	}
	int tx=x+dx[k],ty=y+dy[k];
	dfs(tx,ty,k,now);
}
vector<int>vv,h,s,A,B;
void dfs1(int x,int y,int k,int now) {
	if(c[x][y]=='#'||x<1||y<1||x>n||y>m) return;
	if(c[x][y]=='|'||c[x][y]=='-') {
		cnt++;
		vv.push_back(k);
		a.push_back({x,y});
		if(now==0||now==1) A.pb(cnt);
		else B.pb(cnt);
		if(k==0||k==1) h.push_back(cnt);
		else s.push_back(cnt);
		return ;
	}
	if(c[x][y]=='\\') {
		if(k==0) dfs1(x+dx[3],y+dy[3],3,now);
		else if(k==1) dfs1(x+dx[2],y+dy[2],2,now);
		else if(k==2) dfs1(x+dx[1],y+dy[1],1,now);
		else dfs1(x+dx[0],y+dy[0],0,now);
		return ;
	}
	if(c[x][y]=='/') {
		if(k==3) dfs1(x+dx[1],y+dy[1],1,now);
		else if(k==1) dfs1(x+dx[3],y+dy[3],3,now);
		else if(k==2) dfs1(x+dx[0],y+dy[0],0,now);
		else if(k==0) dfs1(x+dx[2],y+dy[2],2,now);
		return;
	}
	int tx=x+dx[k],ty=y+dy[k];
	dfs1(tx,ty,k,now);
}
fire main() {
	in(t);
	while(t--) {
		op.clear();
		ss.clear();
		in(n),in(m);
		idx=ttt=false;
		rep(i,1,n*m*2) v[i].clear();
		memset(val,0,sizeof val);
		memset(dfn,0,sizeof dfn);
		memset(low,0,sizeof low);
		rep(i,1,n) {
			rep(j,1,m) {
				cin>>c[i][j];
				if(c[i][j]=='.') ss.push_back({i,j});
				else if(c[i][j]=='|'||c[i][j]=='-') op.push_back({i,j});
			}
		}
		int f=0;
		for(auto x:ss) {
			vv.clear();
			cnt=false;
			h.clear(),s.clear(),A.clear(),B.clear(),a.clear();
			int i=x.first,j=x.second;
			rep(k,0,3) {
				int tx=i+dx[k],ty=j+dy[k];
				dfs1(tx,ty,k,k);
			}
			if(cnt==4||!cnt) {
				puts("IMPOSSIBLE");
				f=1;
				break;
			}
			if(cnt==1) {
				if(h.size()) {
					v[get(a[0].first,a[0].second)].push_back(p(get(a[0].first,a[0].second)));
				}else v[p(get(a[0].first,a[0].second))].push_back(get(a[0].first,a[0].second));
			}else if(cnt==2) {
				if(max(A.size(),B.size())==2) {
					puts("IMPOSSIBLE");
					f=1;
					break;
				}
				if(h.size()==2) {
					v[get(a[0].first,a[0].second)].pb(p(get(a[1].first,a[1].second)));
					v[get(a[1].first,a[1].second)].pb(p(get(a[0].first,a[0].second)));
				}else if(s.size()==2) {
					v[p(get(a[0].first,a[0].second))].pb(get(a[1].first,a[1].second));
					v[p(get(a[1].first,a[1].second))].pb(get(a[0].first,a[0].second));
				}else {
					if(vv[0]==1||vv[0]==0) {
						v[get(a[0].first,a[0].second)].push_back(get(a[1].first,a[1].second));
						v[p(get(a[1].first,a[1].second))].push_back(p(get(a[0].first,a[0].second)));
					}else {
						v[get(a[1].first,a[1].second)].push_back(get(a[0].first,a[0].second));
						v[p(get(a[0].first,a[0].second))].push_back(p(get(a[1].first,a[1].second)));
					}
				}
			} else {
				if(A.size()==2) {
					for(auto io:A) {
						if(vv[io-1]==1||vv[io-1]==0) v[p(get(a[io-1].first,a[io-1].second))].pb(get(a[io-1].first,a[io-1].second));
						else v[get(a[io-1].first,a[io-1].second)].pb(p(get(a[io-1].first,a[io-1].second)));
					} 
					if(vv[B[0]-1]==1||vv[B[0]-1]==0) v[get(a[B[0]-1].first,a[B[0]-1].second)].push_back(p(get(a[B[0]-1].first,a[B[0]-1].second)));
					else v[p(get(a[B[0]-1].first,a[B[0]-1].second))].push_back(get(a[B[0]-1].first,a[B[0]-1].second));
				}else {
					for(auto io:B) {
						if(vv[io-1]==1||vv[io-1]==false) v[p(get(a[io-1].first,a[io-1].second))].pb(get(a[io-1].first,a[io-1].second));
						else  v[get(a[io-1].first,a[io-1].second)].pb(p(get(a[io-1].first,a[io-1].second)));
					}
					if(vv[A[0]-1]==1||vv[A[0]-1]==0) v[get(a[A[0]-1].first,a[A[0]-1].second)].push_back(p(get(a[A[0]-1].first,a[A[0]-1].second)));
					else v[p(get(a[A[0]-1].first,a[A[0]-1].second))].push_back(get(a[A[0]-1].first,a[A[0]-1].second));
				}
			}
		} 
		if(f) continue;
		for(auto x:op) {
			cnt=false;
			heng.clear(),shu.clear();
			int i=x.first,j=x.second;
			rep(k,0,3) {
				int tx=i+dx[k],ty=j+dy[k];
				dfs(tx,ty,k,k);
			}
			if(shu.size()) v[get(i,j)].pb(p(get(i,j)));
			if(heng.size()) v[p(get(i,j))].pb(get(i,j));
		}
		if(f) continue;
		rep(i,1,2*n*m) if(!dfn[i]) tarjan(i);
		rep(i,1,n*m) {
			if(val[i]==val[p(i)]) {
				puts("IMPOSSIBLE");
				f=1;
				break;
			}
		}
		if(f) continue;
		cout<<"POSSIBLE\n";
		rep(i,1,n) {
			rep(j,1,m) {
				if(c[i][j]!='|'&&c[i][j]!='-') {
					cout<<c[i][j];
					continue;
				}
				if(val[get(i,j)]<val[p(get(i,j))]) cout<<'|';
				else cout<<'-';
			}
			cout<<endl;
		}
	}
	return false;
}
```
