# 点分治

~~又叫淀粉质。~~

常用于处理树上路径相关问题，可以在 $O(nlog_2(n))$ 左右的时间复杂度内高效处理问题。

# 基本思想

1. 找到当前子树的一个重心 $u$。

2. 将路径分为经过重心和不经过重心的两种。

3. 经过重心：将重心作为根，枚举儿子，用数据结构记录每个节点到重心的路径信息（可以直接记录，也可以分类成 $i$ 到 $u$ 和 $u$ 到 $i$ 的路径），儿子的路径之间合并信息处理问题。

4. 不经过重心：递归处理重心的儿子的子树。

没错，就这么简单，接下来说例题和几个坑点。

# P4149 [IOI2011] Race

显然的模版题，将路径长度和其对应的边数记录下来，代码如下：

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+5,K=1e6+5;
struct node{ll v,w;};
ll genshin=1e13,n,k;vector<node>g[N];
bool vis[N];
ll len[K];//记录对应路径长度的最小边数，如果没有就是INF
vector<node>p;
ll sz[N],mx[N],S,rt;
void find_rt(ll u,ll f){
	sz[u]=1;mx[u]=0;
	for(int i=0;i<g[u].size();i++){
		if(vis[g[u][i].v]||f==g[u][i].v)continue;
		find_rt(g[u][i].v,u);sz[u]+=sz[g[u][i].v];
		mx[u]=max(mx[u],sz[g[u][i].v]);
	}
	mx[u]=max(mx[u],S-sz[u]);
	if(mx[u]<mx[rt]){rt=u;}
}
void find_dis(ll u,ll f,ll dis,ll dep){
	if(dis>k)return;
	p.push_back({dis,dep});
	for(int i=0;i<g[u].size();i++){
		ll v=g[u][i].v,w=g[u][i].w;
		if(vis[v]||f==v)continue;
		find_dis(v,u,dis+w,dep+1);
	}
}
queue<ll>q;
void cal(ll u){
	len[0]=0;
	while(!q.empty())q.pop();
	for(int i=0;i<g[u].size();i++){
		ll v=g[u][i].v,w=g[u][i].w;
		if(vis[v])continue;p.clear();
		find_dis(v,u,w,1);
		for(int j=0;j<p.size();j++){
			ll t1=p[j].v,t2=p[j].w;
			genshin=min(genshin,t2+len[k-t1]);//统计答案
		}
		for(int j=0;j<p.size();j++){
			ll t1=p[j].v,t2=p[j].w;
			q.push(t1);len[t1]=min(len[t1],t2);//加入
		}
	}
	while(!q.empty()){//注意memset不一定能保证时间复杂度
		len[q.front()]=1e9;q.pop();
	}
}
void divide(ll u){
	vis[u]=1;
	cal(u);
	for(int i=0;i<g[u].size();i++){
		ll v=g[u][i].v,w=g[u][i].w;
		if(vis[v])continue;
		S=sz[v];rt=0;mx[0]=1e9;
		find_rt(v,u);
		divide(rt);
	}
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>k;
	for(int i=1;i<n;i++){
		ll u,v,w;cin>>u>>v>>w;u++,v++;
		g[u].push_back({v,w});g[v].push_back({u,w});
	}
	rt=0;mx[0]=1e9;S=n;find_rt(1,0);
	memset(len,0x3f,sizeof(len));
	divide(rt);
	if(genshin>=n)cout<<-1;//如果答案一直没有更新，只能说明无解
	else cout<<genshin;
	return 0;
}
```
坑点：
1. 注意范围 $n$ 和 $k$ 分清楚。

2. 注意不要写成 $\operatorname{divide(v)}$。

3. 注意最开始 $\operatorname{main}$ 函数里面也要先算重心再分治。

4. 注意 $len_0$ 也是一个可行的方案。

# P5306 [COCI2018-2019#5] Transport

比较难，假设重心（根）为 $rt$，先将路径 $(a,b)$ 分为两段，一段是上行路径 $(a,rt)$，一段是下行路径 $(rt,b)$。

先以$rt$为根，求出油量和路程的树上前缀和 $fuel[u]$ 和 $d[u]$。

我们发现，对于一个上行路径 $(a,rt)$，如果他是合法的，那么对于 $(a,rt)$ 上的任意一点 $v$，他都必须满足 $fuel[a]-fuel[v]\geq d[a]-d[v]$，也就是 $fuel[a]-d[a]\geq fuel[v]-d[v]$。因此我们只需要在 $\operatorname{find\underline{~}dis}$ 的过程中记录一个 $maxn$ 表示路径上遇到的 $fuel[v]-d[v]$ 的最大值，用这个判断当前点 $a$ 有没有可能成为一个上行路径的起点，如果可能，将可能的点 $a$ 的 $fuel[a]-d[a]$ 计入数组，代码中为 $s1$。

接着，我们又发现，对于一个下行路径 $(rt,b)$，如果他是合法的，那么对于 $(rt,b)$ 上的任意一点 $v$，都必须满足 $x+fuel[fa[v]]\geq d[v]$，也就是 $x+fuel[fa[v]]-d[v]\geq 0$，其中 $x$ 是上行路径的剩余油量，这个不好判断，我们可以全都先记着，待会判断，对于每一个点 $b$，记录的数据就是 $(rt,b)$ 路径上任意点 $v$ 的 $fuel[fa[v]]-d[v]$ 的最小值，将此最小值记为 $s2$。

最后，我们考虑如何合并答案，我们发现，只要 $s1+s2-a[rt]\geq0$ 就符合要求（当然 $s1$ 和 $s2$ 必须来源于不同子树，而减去 $a[rt]$ 则是因为 $s1$ 和 $s2$ 都统计了一遍 $a[rt]$）

如何实现这个呢？

可以容斥，先提前让答案减去符合 $s1+s2-a[rt]\geq0$ 要求的（其中 $s1$ 和 $s2$  **来源于同一子树**）

然后用双指针统计符合 $s1+s2-a[rt]\geq0$ 要求的（这里的 $s1$ 和 $s2$ 既可以是同一子树，也可以不同，但是因为前面的容斥，剩下的只会是不同子树的）

代码如下（统计答案部分的代码借鉴了 $\text{sprads}$ 的题解）
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e5+5;
ll n,a[N],fuel[N],d[N];
struct node{ll v,w;};
vector<node>g[N];bool vis[N];
ll sz[N],rt,S,mx[N];//求重心
ll s1[N],s2[N],cnt1,cnt2;//单个儿子
ll q1[N],q2[N],tot1,tot2;//所有儿子
ll genshin=0;//统计答案
void find_rt(ll u,ll f){
	sz[u]=1;mx[u]=0;
	for(int i=0;i<g[u].size();i++){
		ll v=g[u][i].v;
		if(v==f||vis[v])continue;
		find_rt(v,u);sz[u]+=sz[v];
		mx[u]=max(mx[u],sz[v]);
	}
	mx[u]=max(mx[u],S-sz[u]);
	if(mx[u]<mx[rt])rt=u;
}
void find_dis(ll u,ll f,ll maxn,ll minn){
	if(fuel[u]-d[u]>=maxn){s1[++cnt1]=fuel[u]-d[u];}maxn=max(maxn,fuel[u]-d[u]);
	s2[++cnt2]=minn;
	for(int i=0;i<g[u].size();i++){
		ll v=g[u][i].v,w=g[u][i].w;
		if(v==f||vis[v])continue;
		fuel[v]=fuel[u]+a[v],d[v]=d[u]+w;
		find_dis(v,u,maxn,min(minn,fuel[u]-d[v]));
	}
}

void cal(ll u){
	tot1=tot2=0;fuel[u]=a[u];d[u]=0;
	for(int i=0;i<g[u].size();i++){
		ll v=g[u][i].v,w=g[u][i].w;cnt1=cnt2=0;
		if(vis[v])continue;
		fuel[v]=fuel[u]+a[v];d[v]=d[u]+w;
		find_dis(v,u,fuel[u]-d[u],fuel[u]-d[v]);
		sort(s1+1,s1+cnt1+1);sort(s2+1,s2+cnt2+1);
		for(int j=cnt2,k=1;j>=1;j--){//双指针减去同一子树
			while(k<=cnt1&&s1[k]+s2[j]-fuel[u]<0)k++;
			genshin-=cnt1-k+1;
		}
		for(int i=1;i<=cnt1;i++)q1[++tot1]=s1[i];
		for(int i=1;i<=cnt2;i++)q2[++tot2]=s2[i];
	}
	sort(q1+1,q1+tot1+1);sort(q2+1,q2+tot2+1);
	for(int j=tot2,k=1;j>=1;j--){//双指针统计答案
		if(q2[j]>=0){genshin++;}//注意自己也能做贡献，相当于是(rt,b)
		while(k<=tot1&&q1[k]+q2[j]-fuel[u]<0)k++;
		genshin+=tot1-k+1;
	}
	genshin+=tot1;//(a,rt)的上行路径
}
void divide(ll u){
	vis[u]=1;cal(u);
	for(int i=0;i<g[u].size();i++){
		ll v=g[u][i].v,w=g[u][i].w;
		if(vis[v])continue;
		S=sz[v];rt=0;mx[0]=1e9;
		find_rt(v,u);divide(rt);
	}
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){cin>>a[i];}
	for(int i=1;i<n;i++){
		ll u,v,w;cin>>u>>v>>w;
		g[u].push_back({v,w});g[v].push_back({u,w});
	}
	S=n;rt=0;mx[0]=1e9;
	find_rt(1,0);
	divide(rt);
	cout<<genshin;
	return 0;
}
```

坑点：注意 $s1$ 和 $s2$ 自己也可以独立做贡献（就是 $(a,rt)$ 和 $(rt,b)$ 本身也是合法路径）

~~另外，用genshin当变量名统计答案真的超酷的好嘛~~
# 题外话

点分治功能非常强大，~~甚至可以瞎搞~~

比如说我的另一篇未发布的题解（因为太奇怪了，没发）

[点分治过树形dp](https://www.luogu.com.cn/blog/379261/p3047-usaco12feb-nearby-cows-g-ti-xie)

（不过这是纯粹瞎搞，正常学算法的灵长类可以忽略）
