常数不好被卡常了qwq，卡了两页才过。

虽然窝还没玩过《彼方的她》，但是背景图片很好看！

---

首先看最短路，如果长度 $len\geq t$ 那么直接输出 $len-t$。

否则我们设 $g_{i,j}$ 表示能不能正好用 $i$ 的时间走完第 $j$ 条边，停在这条边的末尾。这个边是有方向的，所以 $j$ 的大小可以达到 $2m$。

我们额外维护数组 $f_{i,j}$ 表示有多少条不同的边可以正好用 $i$ 个时间停在 $j$ 这个点。那么用这两个数组就可以完成 $g$ 和 $f$ 的转移，不能走回头路的条件只需要容斥一下就好了。

然后你把边两头的点离散化一下，一算复杂度不会超过 $\Theta(mt)$，所以直接做完了！吗？

$\color{red}0\color{black}\leq w \leq 10^6$。

噔噔咚。

请看这组数据：

![](https://cdn.luogu.com.cn/upload/image_hosting/fhgugx1x.webp)

答案是 $0$。你可以不断在两边绕圈让长度正好是 $7$。所以说你还需要额外对于每一个 $i$ 跑一个广搜，来表示你可以经过长度为 $0$ 的边而不改变 $i$ 的值。

这样大概就做完了。实现较优即可通过本题。还需要注意空间常数。

代码如下：

```cpp
#include <bits/stdc++.h>
#define ll long long
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
/*
by qqqaaazzz
*/
int n,m,want;
struct Node{
	int x,y,z;
};
Node t[400010];
vector<signed>f[2010];
vector<signed>g[2010];
int idx;
vector<pair<int,ll> >v[200010];
ll dis[200010],vis[200010];

ll Dijkstra(){
	memset(dis,0x3f,sizeof(dis));
	for(int i=1;i<=m;i++){
		v[t[i].x].push_back({t[i].y,t[i].z});
	}
	priority_queue<pair<ll,int>,vector<pair<ll,int>>,greater<pair<ll,int> > >q;
	q.push({0,n});
	dis[n]=0;
	while(!q.empty()){
		pair<int,int>f=q.top();
		q.pop();
		if(vis[f.second])continue;
		vis[f.second]=1;
		for(auto i : v[f.second]){
			if(dis[f.second]+i.second<dis[i.first]){
				dis[i.first]=dis[f.second]+i.second;
				q.push({dis[i.first],i.first});
			}
		}
	}
	return dis[1];
}
int h[1000010],ne[1000010],e[2000010],idx7;
void add(int x,int y){
	++idx7;
	e[idx7]=y;
	ne[idx7]=h[x];
	h[x]=idx7;
} 
int mp[400010];
int cnt;
int q[400010]; 

signed main()
{
	FAST; 
	cin>>n>>m>>want;
	for(int i=1;i<=m;i++){
		cin>>t[i].x>>t[i].y>>t[i].z;
		mp[++cnt]=t[i].x;
		mp[++cnt]=t[i].y;
		
		t[m+i]=t[i];
		swap(t[m+i].x,t[m+i].y);
	}
	sort(mp+1,mp+cnt+1);
	for(int i=1;i<=cnt;i++){
		if(mp[i]!=mp[i-1])mp[++idx]=mp[i];
	}
	m*=2;
	ll dis=Dijkstra();
	if(dis>want){
		cout<<dis-want;
		return 0;
	}
	int ans=abs(dis-want);
	
	for(int i=1;i<=m;i++){
		if(i>m/2){
			t[i].x=t[i-m/2].y;
			t[i].y=t[i-m/2].x;
		}
		else{
			t[i].x=lower_bound(mp+1,mp+idx+1,t[i].x)-mp;
			t[i].y=lower_bound(mp+1,mp+idx+1,t[i].y)-mp;
		}
		if(t[i].z==0){
			add(t[i].x,i);
		}
	}
	for(int i=0;i<=2*want;i++){
		f[i].reserve(idx+1);
		g[i].reserve(m+1);
		for(int j=0;j<=idx;j++)f[i][j]=0;
		for(int j=0;j<=m;j++)g[i][j]=0;
	}
	int E=lower_bound(mp+1,mp+idx+1,n)-mp;
	for(int i=1;i<=m;i++){
		if(t[i].x==E){
			if(t[i].z<=2*want)g[t[i].z][i]=1;
		}
	}
	int G=lower_bound(mp+1,mp+idx+1,1)-mp;
	for(int i=0;i<=want+ans;i++){
		int l=1,r=0;
		for(int j=1;j<=idx;j++)vis[j]=0;
		for(int j=1;j<=m;j++){
			if(i-t[j].z>=0&&t[j].z)g[i][j]+=f[i-t[j].z][t[j].x];
			if(g[i][j]){
				g[i][j]=1;
				if(vis[t[j].y]<2&&t[j].x!=G){
					++vis[t[j].y];
					q[++r]=j;
				}
			}
			else g[i][j]=0;
		}
		while(l<=r){
			int f=q[l++];
			for(int u=h[t[f].y];u;u=ne[u]){
				int j=e[u];
				if(t[j].y!=t[f].x&&g[i][j]==0&&t[j].x!=G){
					g[i][j]=1;
					if(vis[t[j].y]<2){
						++vis[t[j].y];
						q[++r]=j;
					}
				}
			}
		}
		for(int j=1;j<=m;j++){
			if(t[j].y==G&&g[i][j]){
				ans=min(ans,abs(want-i));
			}
			if(t[j].x==G)continue;
			f[i][t[j].y]+=g[i][j];
			if(t[j].z&&i+t[j].z<=2*want) g[i+t[j].z][(j<=m/2?j+m/2:j-m/2)]-=g[i][j];
		}
	}
	cout<<ans;
	return 0;
}
```



附：提供两组数据，可以方便调试：

```
16 17 7
1 16 1
16 2 1
2 3 0
3 4 0
4 5 0
5 6 0
6 7 0
7 5 0
16 8 0
8 9 0
9 10 0
10 11 0
11 12 0
12 9 0
2 13 0
13 14 0
8 15 0
answer : 0

16 17 10
1 2 1
1 3 1
1 7 1
1 10 1
1 14 1
2 4 0
2 10 1
3 6 1
3 13 0
4 5 1
4 9 1
5 8 0
9 12 0
10 11 1
11 15 0
11 16 0
13 16 1
answer : 7
```
