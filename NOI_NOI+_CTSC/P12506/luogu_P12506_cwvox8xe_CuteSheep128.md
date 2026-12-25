模拟赛搬了，过了。

首先注意到等价于建图后连通块是否是二分图，如果会这个你就会前八个点了。

不难发现第 $9$ 个点看起来不知道在说什么，考虑从此入手。

我们合理猜测大概率边数不会很多，考虑如何找边，同时在找边的过程中我们也能证明边数确实不多。

一个很厉害的事情：考虑将平面划分为若干个 $\frac{\sqrt{2}}{4}r\times \frac{\sqrt{2}}{4}r$ 的矩形，那么一个矩形内只会有至多 $1$ 个点。

好的，矩形之间能连到的位置有限差不多只有 $80$ 个矩形，恭喜你，你会这个点了。

为啥这样会错，因为一个矩形内会有多个点，暴力连边就烂完了。

考虑一个矩形有多个点咋办，由于先将矩形大小调成 $\frac{1}{\sqrt{2}}r\times \frac 1{\sqrt{}2}r$。这时两个矩形之间有边的数量可以控制到 $20$ 个。

好的，定义一个矩形是大的当且仅当这个矩形内部有三个点以上。否则是小的。

小块内部，大块对小块，小块对小块的正确性显然，暴力连是对的。

对与大块内部，我们出奇地发现一个矩形内的点可以相互到达，也就是说这个矩形内一定会有个奇环，考虑到连成完全图会死掉，就让点中有个奇环还互相连通就行了。

而大块对大块你发现这样的边没有也不劣，因为如果用这条边构成奇环，但大块内部已经有个奇环了。

好的，这样就完成了建图，直接判二分图即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n;
long long r;
long  double B;
struct node{
	int x,y;
}a[100005];
int blcnt;
bool co[100005];
int fa[100005];
bool vis[100005],ans[100005];
vector<int>vec[100005];
vector<int>vec2[100005];
map<pair<int,int>,int >mp;
bool flag=0;
bool check(node x,node y){
	return ((long long)(x.x-y.x)*(x.x-y.x)+(long long)(x.y-y.y)*(x.y-y.y))<=r*r;
}
int find(int u){
	if(fa[u]==u)return u;
	return fa[u]=find(fa[u]);
}
void addedge(int u,int v){
	if(u<v)swap(u,v);
	//if(u==1||v==1)cout<<u<<" "<<v<<'\n';
	vec2[u].push_back(v);
	vec2[v].push_back(u);
	u=find(u);v=find(v);
	fa[u]=v;
}
void dfs(int u){
//	cout<<"dfs"<<u<<'\n';
	vis[u]=1;
	for(int i=0;i<vec2[u].size();i++){
		int v=vec2[u][i];
		if(vis[v]){
			if(co[v]==co[u])flag=1;
			continue;;
		}
		co[v]=co[u]^1;
		dfs(v);
	}
}
int main(){
	// freopen("eightfour.in","r",stdin);
	// freopen("eightfour.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>r;
	B=r*1.0/sqrt(2);
	for(int i=1;i<=n;i++){
		cin>>a[i].x>>a[i].y;
		int X=(a[i].x/B),Y=(a[i].y/B);
		fa[i]=i;
		if(mp[{X,Y}]==0)mp[{X,Y}]=++blcnt;
		vec[mp[{X,Y}]].push_back(i);
	}
	for(auto v:mp){
		int bx=v.first.first,by=v.first.second;
		int id=v.second,siz=vec[id].size();
		if(vec[id].size()>=3){
			for(int i=0;i<siz-1;i++){
				int u=vec[id][i],v=vec[id][i+1];
				addedge(u,v);
			}
			addedge(vec[id][0],vec[id][2]);
			continue;
		}
		if(siz==2)addedge(vec[id][0],vec[id][1]);
		for(int i=-2;i<=2;i++){
			for(int j=-2;j<=2;j++){
				if(i==0&&j==0)continue;
                if(abs(i)+abs(j)>3)continue;
				int nbx=bx+i,nby=by+j;
				if(!mp.count({nbx,nby})){
					continue;
				}
				int id2=mp[{nbx,nby}];
				//if(siz==2&&vec[id2].size()==1)continue;
				for(int k=0;k<siz;k++){
					for(int l=0;l<vec[id2].size();l++){
						int u=vec[id][k],v=vec[id2][l];
						if(check(a[u],a[v])){
							addedge(u,v);
						}
					}
				}
			}
		}
	}
	for(int i=1;i<=n;i++){
		find(i);
		if(fa[i]==i){
			flag=0;
			dfs(i);
			ans[i]=flag;
		}
	}
	for(int i=1;i<=n;i++)cout<<ans[find(i)];
	cout<<'\n';
	return 0;
}

```
