有一个不用管基环树直径的做法，好像没人这么做，故写一篇题解。

### Solution

首先注意到选择的节点要不然在原图的点上，要不然在边上且离两端点的距离为 $0.5$ 的整数倍。

为了避免小数，将所有边权乘二，答案除以二即可。

考虑一个朴素的暴力，直接枚举所有的可能点，并求其到所有点距离的最大值，再对所有点的答案取 $\min$ 即可，复杂度 $O(n^3V)$，考虑优化。

#### Part1
先考虑选择的点在**环上某点**的情况。

设环上有 $m$ 个点，第$i$个点为 $a_i$，所选点为 $a_i$，每个节点到子树内最深的节点的距离为 $d_i$，环上两点间距离为 $dis_{i,j}$，则所选点的答案为 $\max(dis_{i,j}+d_{a_j})$。

这个 $dis_{i,j}$ 很讨厌，把 $dis$ 做成前缀形式，新的 $dis_i$ 的定义表示从环上第一个点到第 $i+1$ 个点的距离，特别的，$dis_m$ 是环的长度。

那么两点 $x,y(x \le y)$ 间的距离是 $\min(dis_{y-1}-dis_{x-1},dis_m-dis_{y-1}+dis_{x-1})$。

对编号小于 $i$ 的和大于 $i$ 的分开处理，每部分可以二分一下，$j>i$ 则求出某一段是 $dis_{j-1}-dis_{i-1}$ 还是 $dis_m-dis_{j-1}+dis_{i-1}$，否则求是$dis_{i-1}-dis_{j-1}$ 还是 $dis_m-dis_{i-1}+dis_{j-1}$，二分完后注意到答案与 $j$ 有关的要不然是 $d_{a_j}+dis_{j-1}$，要不然是 $d_{a_j}-dis_{j-1}$，直接ST表维护区间最值即可。

#### Part2

再考虑选择的点在**树上某点或边**的情况。

![](https://cdn.luogu.com.cn/upload/image_hosting/q5m8o1ts.png)

红蓝绿橙边分别是答案路径的几种可能，可以注意到答案要不然从环上一点的答案来，要不然从树上某一点到子树内最大距离或次大距离来，要不然是子树内最大距离。

那么遍历子树，维护一个 $Dis$ 变量表示到子树外节点的最长距离，更新则是 $Dis'=\max(Dis,d2_x)+w$ 或 $Dis'=\max(Dis,d_x)+w$，$d2$表示子树内次大距离，使用那个式子取决于儿子是最大还是次大，不过儿子如果是次大是没用的，所以可以不管次大的儿子，但是对复杂度没什么优化。故树上点的答案就是 $\max(Dis,d_x)$。

再看树上的边 $(x,fa_x)$，设点位于 $x$ 往上走 $k$ 的位置，那么答案是 $\min(Dis-k,d_x+k)$，显然在 $k$ 取 $\frac{Dis-d_x}{2}$ 时最优，注意要对 $0$ 取 $\max$，以及对 $w$ 取 $\min$，以保证可行性。

#### Part3

最后考虑选在**环上的边**的情况。

先考虑朴素的做法，即对于一条边 $(a_i,a_{i+1})$，枚举所选点到 $a_i$ 的长度，再仿照之前的 $Part1$ 的情况来求即可。

由于 $Part1$ 内变量较多，用数学办法可能不太好做，考虑单调性发现随着 $k$ 的增大，答案一定先变少再变多，画个图还是比较容易想到的，所以可以二分单调性或者三分，求最小值即可。

#### 总结

复杂度最高的 $Part3$ 是二分套二分套 ST 表或者三分套二分套 ST 表，复杂度 $O(n\log^2n)$。

### Code


```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=1e5+10;
int n,root,cnt,ans=1e18,a[N],d[N],d2[N],f[N],dis[N],vis[N],maxx1[N][21],maxx2[N][21];
vector<pair<int,int> > v[N];
stack<int> s;
void add(int x,int y,int w){
	v[x].push_back(make_pair(y,w));
	v[y].push_back(make_pair(x,w));
}
int query1(int l,int r){
	if(l>r) return -1e16;
	int len=log2(r-l+1);
	return max(maxx1[l][len],maxx1[r-(1<<len)+1][len]);
}
int query2(int l,int r){
	if(l>r) return -1e16;
	int len=log2(r-l+1);
	return max(maxx2[l][len],maxx2[r-(1<<len)+1][len]);
}
void dfs(int x,int fa){
	vis[x]=1;
	for(int i=0;i<v[x].size();i++){
		int y=v[x][i].first;
		if(y==fa) continue;
		if(vis[y]){
			root=y;
			return;
		}
		dfs(y,x);
		if(root) return;
	}
}
void dfs2(int x,int fa){
	s.push(x);
	for(int i=0;i<v[x].size();i++){
		int y=v[x][i].first;
		if(y==fa) continue;
		if(y==root){
			while(!s.empty()){
				a[++cnt]=s.top();
				vis[a[cnt]]=1;
				s.pop();
			}
			return;
		}
		dfs2(y,x);
		if(cnt) return;
	}
	s.pop();
}
void dfs3(int x,int fa){
	for(int i=0;i<v[x].size();i++){
		int y=v[x][i].first,w=v[x][i].second;
		if(y==fa || vis[y]) continue;
		dfs3(y,x);
		if(d[y]+w>d[x]){
			d2[x]=d[x];
			d[x]=d[y]+w;
		}else if(d[y]+w>d2[x]) d2[x]=d[y]+w;
	}
}
void dfs4(int x,int fa,int dis){
	if(fa){
		int r;
		for(int i=0;i<v[x].size();i++){
			int y=v[x][i].first,w=v[x][i].second;
			if(y==fa) r=w;
		}
		int z=max(0ll,min(r,(dis-d[x])/2));
		ans=min(ans,max(d[x]+z,dis-z));
	}
	for(int i=0;i<v[x].size();i++){
		int y=v[x][i].first,w=v[x][i].second;
		if(y==fa || vis[y]) continue;
		if(d[y]+w==d[x]) dfs4(y,x,max(dis,d2[x])+w);
	}
}
int solve(int i,int sum,int y){
	//1~i-1
	int l=1,r=i-1,anss=i-1;
	while(l<=r){
		int mid=(l+r)>>1;
		if(dis[mid-1]>=y-dis[cnt]/2) anss=mid,r=mid-1;
		else l=mid+1;
	}
	sum=max(sum,dis[cnt]-y+query1(1,anss-1));
	sum=max(sum,y+query2(anss,i-1));
	//i+1~cnt
	l=i+1; r=cnt; anss=i+1;
	while(l<=r){
		int mid=(l+r)>>1;
		if(dis[mid-1]<=dis[cnt]/2+y) anss=mid,l=mid+1;
		else r=mid-1;
	}
	sum=max(sum,query1(1,anss)-y);
	sum=max(sum,query2(anss+1,cnt)+dis[cnt]+y);
	return sum;
} 
signed main(){
	int x,y,w;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>x>>y>>w;
		add(x,y,2*w);
	}
	dfs(1,0);
	memset(vis,0,sizeof(vis));
	dfs2(root,0);
	for(int i=1;i<=cnt;i++) dfs3(a[i],0);
	for(int i=1;i<=cnt;i++){
		int x=a[i];
		for(int j=0;j<v[x].size();j++){
			int y=v[x][j].first,w=v[x][j].second;
			if(y==a[i%cnt+1]) dis[i]=w;
		}
		dis[i]+=dis[i-1];
	}
	for(int i=1;i<=cnt;i++){
		maxx1[i][0]=d[a[i]]+dis[i-1];
		maxx2[i][0]=d[a[i]]-dis[i-1];
	}
	for(int i=1;i<=20;i++){
		for(int j=1;j+(1<<i)-1<=cnt;j++){
			maxx1[j][i]=max(maxx1[j][i-1],maxx1[j+(1<<(i-1))][i-1]);
			maxx2[j][i]=max(maxx2[j][i-1],maxx2[j+(1<<(i-1))][i-1]);
		}
	}
	for(int i=1;i<=cnt;i++){
		int x=a[i];
		f[i]=solve(i,0,dis[i-1]);
		dfs4(x,0,f[i]);
		f[i]=max(f[i],d[x]);
		ans=min(ans,f[i]);
	}
	for(int i=1;i<=cnt;i++){
		int x=a[i];
		int lk=1,rk=dis[i]-dis[i-1]-1,ansk=1;
		while(lk<=rk){
			int k=(lk+rk)>>1;
			int sum1=solve(i,k+d[x],dis[i-1]+k);
			int sum2=solve(i,k+d[x]+1,dis[i-1]+k+1);
			if(sum2<sum1) ansk=k+1,lk=k+1;
			else rk=k-1;
		}
		ans=min(ans,solve(i,ansk+d[x],dis[i-1]+ansk));
	}
	printf("%.1lf",ans/2.0);
	return 0;
}
```
