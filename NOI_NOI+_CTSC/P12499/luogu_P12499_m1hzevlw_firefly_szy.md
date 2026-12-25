出题人牛牛牛！

## 题意
给定一棵 $n$ 个点的带边权无向树。

$\operatorname{dis}(u,v)$ 表示从 $u$ 到 $v$ 的路径长度。

$f(x,u,v)$ 表示 $u\to v$ 简单路径上离 $x$ 最近的一个点到 $v$ 的距离。

$g(u,v)=\frac{1}{n}\sum_{x=1}^nf(x,u,v)$。

给定一个常数 $k$，求有多少有序对 $(u,v)$ 使得 $g(u,v)\ge \frac{1}{2}\operatorname{dis}(u,v)+k$。

## 思路
首先我们尝试推题目给的式子。

$$
\textstyle \frac{\sum_{x=1}^{n} f(x,u,v)}{n}  \ge \frac{dis(u,v)}{2}+k
$$

$$
\textstyle 2\sum_{x=1}^{n} f(x,u,v) \ge n \cdot\ dis(u,v) + 2nk
$$

然后我们画图就注意到两个式子。

$$
\textstyle f(u,x,v)+f(v,x,u)=dis(u,v)
$$

$$
\textstyle f(u,x,v)−f(v,x,u)=dis(x,v)−dis(x,u)
$$

::::info[说明]
画个图好理解一点。

![](https://cdn.luogu.com.cn/upload/image_hosting/i2s5819a.png?x-oss-process=image)

- 对于式子一：


  绿色表示 $f(u,x,v)$，紫色表示 $f(u,x,v)$。

  显然成立。

- 对于式子二：

  绿色表示 $f(u,x,v)$，紫色表示 $f(u,x,v)$，蓝色表示 $dis(x,v)$，红色表示 $dis(x,u)$。

  显然成立。
::::

于是我们把这两个玩意代入，先一后二，就会得到一个非常优美的可爱式子。

$$
\textstyle \sum_{x=1}^{n} \big( f(x,u,v) - f(x,v,u) \big) \ge 2nk
$$

这简直太棒了。

题目转化为统计所有 $dis(x,y)$。用双指针统计答案就能过了。

## 代码
::::success[624ms]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
struct Edge{
	int to,ne,w;
}ed[2000010];
int cnt,head[2000010];
void add_edge(int x,int y,int z){
	ed[++cnt].ne=head[x];
	head[x]=cnt;
	ed[cnt].to=y;
	ed[cnt].w=z;
}
int n,k;
int siz[1000010];
int c[1000010];
void dfs1(int u,int f,int d){
	siz[u]=1;
	c[1]+=d;
	for(int i=head[u];i;i=ed[i].ne){
		int v=ed[i].to;
		if(f==v) continue;
		dfs1(v,u,d+1);
		siz[u]+=siz[v];
	}
}
void dfs2(int u,int f){
	for(int i=head[u];i;i=ed[i].ne){
		int v=ed[i].to;
		if(f==v) continue;
		c[v]=c[u]-siz[v]*ed[i].w+(n-siz[v])*ed[i].w;
		dfs2(v,u);
	}
}
void solve(){
	cin>>n>>k;
	for(int i=1;i<=n;i++){
		head[i]=0;
	}
	for(int i=1;i<n;i++){
		int x,y,z; cin>>x>>y>>z;
		add_edge(x,y,z);
		add_edge(y,x,z);
	}
	dfs1(1,0,0);
	dfs2(1,0);
	sort(c+1,c+n+1);
	int tot=0;
	int ans=0;
	for(int i=1;i<=n;i++){
		while(c[tot+1]+((k*n)<<1)<=c[i]) ++tot;
		ans+=tot;
	}
	cout<<ans<<'\n';
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int t; cin>>t;
	while(t--){solve();}
	return 0;
}
```
::::
