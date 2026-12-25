## 题意简述

给一个 $n\times m$ 的网格，只能向右、向下行走。
定义一个局面是**好的**：存在一条从 $(1,1)$ 到 $(n,m)$，只向右、向下、不经过障碍的路径。

现在有 $Q$ 次询问：尝试在 `(x,y)` 放家具。

- 放完之后局面仍然是好的：放上，输出 `1`；
- 否则：不放，输出 `0`。

## 解法

首先一种贪心的发现就是维护左下角的一条路径和右上角的一条路径，并取交集，就是不能放置家具的地方，然后每次询问进行动态更新，这种做法显然会超时。

接下来，我们定义**死格**为从起点到不了的点，或到不了终点的点，这样的点也可以视为障碍物。而且很显然可以发现，死格的数量只会增加不会减少。

接下来想一下怎么判定：

- 如果当前位置已经是死格，直接放。
- 如果当前位置是活格，那么如果他在两条路径的必经点上，那么不放，否则就放，并更新死格。

考虑怎么优化判定必经点和动态更新：

固定一行 $x$，设 $y$ 左边最近的死格是 `L`，右边最近的死格是 `R`，不存在设为 `0` 或 `m+1`。那么 $y$ 所在的活格段是 `(L,R)`。

如果 `(x,y)` 是必经点，应该有三个条件：

- **本行只有这一个活格**。
- **右边不能从上面绕过去**。也就是第 $x-1$ 行的 `[y+1,R-1]` 全是死格。
- **左边不能从下面绕过去**。也就是第 $x+1$ 行的 `[L+1,y-1]` 全是死格。

接着考虑怎样更新死格：当 `(x,y)` 变成死格后：

- 左边邻居变成死格：它不能往下，右边又是死格，到不了终点。也就是 `x==n` 或 `vis[x+1][y-1]` 是死格。
- 右边邻居变成死格：它不能从上面来，左边又是死格，起点来不了。也就是 `x==1` 或 `vis[x-1][y+1]` 是死格。
- 上面邻居变成死格：它不能往下，右边又是死格，到不了终点。也就是 `y==m` 或 `vis[x-1][y+1]` 是死格。
- 下面邻居变成死格：它不能从上面来，左边又是死格，起点来不了。也就是 `y==1` 或 `vis[x+1][y-1]` 是死格。

我们可以使用树状数组维护某行前缀几列有多少死格，从而查出第几个死格的位置，并用数组记录某行总死格数目。

::::success[code]
```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1005;
int n,m,P,Q,x,y,bit[N][N],sum[N],head;
bool vis[N][N];
vector<pair<int,int>> que;
void add(int x,int y,int v){
	for(int j=y;j<=m;j+=j&-j) bit[x][j]+=v;
}
int query(int x,int y){
	int s=0;
	for(int j=y;j>0;j-=j&-j) s+=bit[x][j];
	return s;
}
int kth(int x,int k){//查询第几个死格
	int idx=0;
	for(int step=P;step;step>>=1){
		int nxt=idx+step;
		if(nxt<=m&&bit[x][nxt]<k){
			idx=nxt;
			k-=bit[x][nxt];
		}
	}
	return idx+1;
}
void update(int x,int y){//更新死格
	if(vis[x][y]) return;
	vis[x][y]=true;
	add(x,y,1);
	sum[x]++;
	que.push_back({x,y});
}
void upd(){//更新死格及周围
	for(;head<que.size();++head){
		int x=que[head].first,y=que[head].second;
		if(y>1&&!vis[x][y-1]&&(x==n||vis[x+1][y-1])) update(x,y-1);
		if(y<m&&!vis[x][y+1]&&(x==1||vis[x-1][y+1])) update(x,y+1);
		if(x>1&&!vis[x-1][y]&&(y==m||vis[x-1][y+1])) update(x-1,y);
		if(x<n&&!vis[x+1][y]&&(y==1||vis[x+1][y-1])) update(x+1,y);
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	P=1;
	while((P<<1)<=m) P<<=1;
	for(int i=1,c;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>c;
			if(c==1) update(i,j);
		}		
	}
	upd();//初始更新
	cin>>Q;
	while(Q--){
		cin>>x>>y;
		if(vis[x][y]){
			cout<<"1\n";
			continue;
		}
		int cnt=query(x,y-1),tot=sum[x];
		int L=cnt?kth(x,cnt):0,R=(cnt==tot)?m+1:kth(x,cnt+1);
		bool flag=0;
		if(tot==m-(R-L-1)){//只有一个活格
			bool up=(x==1)||(query(x-1,R-1)-query(x-1,y)==(R-1)-y);//不能从上面绕
			bool down=(x==n)||(query(x+1,y-1)-query(x+1,L)==(y-1)-L);//不能从下面绕
			flag=up&&down;
		}
		if(flag) cout<<0<<'\n';
		else{
			update(x,y);
			upd();
			cout<<1<<'\n';
		}
	}
	return 0;
}
