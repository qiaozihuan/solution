## 题解：P6922 \[ICPC 2016 WF] Longest Rivers

好神的一道题，~~读题难度堪比 subway~~。

尝试写一篇好懂点的。

### 题意简述

显然，整个河流系统可以看成一颗以 0 为根的树。节点分为汇合点和源头两种。

在一个汇合点 $u$，有若干支流流进来，汇合之后只有一条干流继续往下游（往大海方向）走。
你必须**挑选其中一条支流的名字作为干流名字**：

1. 被选中的那条支流：它的名字保留，它的总长度可以继续累加后面下游河道的长度；
2. 所有没被选中的支流：到此截止，长度不再增加，它的最终长度就是它到这个汇合点为止的长度。

求每个河流可能拿到的最考前排名。

### 贪心策略

假设 $n$，$m$ 数据范围比较小的情况下，我们很容易能够想到一种暴力解法。这种解法的思路基于一个贪心策略，即为：

1. 首先枚举“询问”的河流，容易想到，如果要让它的排名更靠前，无疑是要让它变得最长，所以直接让其延伸到 0 号节点，这样不仅能增长这条河流的长度，同时还“压制”了与其竞争变得更加长的河流，一箭双雕。

2. 接着考虑每一个河流的交汇点。计算出当前枚举到的河流的最长长度对我们来说不是什么难事，这里要分情况讨论。

:::info[分类讨论]{open}
接下来的内容，设当前枚举到的这条河流最长的长度为 $L_x$。则对于每一个节点来说：

- 如果这个节点是美剧到的河流要经过的节点，直接让枚举到的这条河流流走即可。
- 枚举到的河流不经过这里，且这个节点的“子河流”中已经存在一条河流长度 $L \gt L_x$，取这条河流，让他向下延伸。感性的理解一下：一条河流你再怎么努力也达到不了人家现在的高度，~~天赋决定你们俩就是云泥之别~~，还不如让他帮帮你，牵制住别的和你实力差不多的，~~防止他们变得更强~~。
- 第二种情况是这个节点的所有“子河流”中只存在 $L \leq L_x$，这种情况也很好办，直接让最短的那条河流继承这一段距离即可。同样感性的理解一下：你是这群河流中最强的，你想要完全掌控他们，使他们一直比你菜，但他们总有一个人会变得更强，所以你让最弱的变强，这样你仍然能掌控所有河流的概率更高，~~该死的控制欲~~。
:::

### $O(n^2)$ 解法

然后我们根据这个贪心思路就可以想出一个朴素的思路：枚举河流，算出长度，并在这条河流要经过的节点上打上标记。然后从根节点开始搜索，先向子树搜索。拿到所有汇集到这个点的河流，比较他们的长度，进行排序，然后按上面的贪心策略讨论即可，将得到的仅有的一条新河流向父亲节点转移。

对于排名，我们相当于统计 $\gt L_x$ 的河流数量，记作 $cnt$，答案就是 $cnt+1$。

:::success[code1]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+5;
int n,m,len,l[N],r;
bool vis[N];
struct River{
	string name;
	int pos,len,id;
}a[N];
struct node{
	int v,w;
}f[N<<1];
vector<node> g[N<<1];
bool cmp(node a,node b){
	return a.w<b.w;
}
int get_dis(int u,int nw){
	vis[u]=1;
	if(u==0) return nw;
	return get_dis(f[u].v,nw+f[u].w);
}
int dfs(int u,int fa,int dis){
	if(u>m) return u;
	vector<int> tmp;
	for(auto p:g[u]){
		int v=p.v,w=p.w;
		if(v==fa) continue;
		tmp.push_back(dfs(v,u,w));
	}
	vector<node> arr;
	for(int val:tmp) arr.push_back({val,l[val-m]});
	sort(arr.begin(),arr.end(),cmp);
	reverse(arr.begin(),arr.end());
	if(vis[u]==1) return r+m;
	else if(arr[0].w>len){
		l[arr[0].v-m]+=dis;
		return arr[0].v;
	}else{
		int idx=arr.size()-1;
		l[arr[idx].v-m]+=dis;
		return arr[idx].v;
	}
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i].name>>a[i].pos>>a[i].len;
		a[i].id=i+m;
		g[a[i].pos].push_back({a[i].id,a[i].len});
		g[a[i].id].push_back({a[i].pos,a[i].len});
		f[a[i].id]={a[i].pos,a[i].len};
	}
	for(int i=1,fa,w;i<=m;i++){
		cin>>fa>>w;
		g[fa].push_back({i,w});
		g[i].push_back({fa,w});
		f[i]={fa,w};
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++) vis[j]=0;
		len=get_dis(a[i].id,0);
		for(int j=1;j<=n;j++){
			if(i==j) l[j]=len;
			else l[j]=a[j].len;
		}
		r=i;
		for(auto p:g[0]){
			int v=p.v,w=p.w;
			dfs(v,0,w);
		}
		int cnt=0;
		for(int j=1;j<=n;j++) if(l[j]>len) cnt++;
		cout<<a[i].name<<' '<<cnt+1<<'\n';
	}
	return 0;
}

```
:::

这样做实测能过 17 个点，正确率已经超过 $50\%$。说实话这道题真的是一个练习打部分分的好题，只可惜这道题是 ICPC 赛制的。

### 优化和 $O(n \log n)$ 解法

接下来我们把根节点到节点 $u$ 的长度记作 $dis_u$，源头节点编号记作 $m+1,m+2,\dots,m+n$。可见，$dis_u$ 就是这条河在最优方案下的最终长度，不可能更大。

现在考虑一个问题：**单独一棵脱离主干道的子树，怎么压制？**

假设现在有一个汇合点 $x$，它的下游边已经被目标河流 $S$ 占用了（这条下游边不能给 $x$ 子树里面任何支流）。现在只看 $x$ 的子树：子树内部有自己的支流、汇合点，我们可以自由在子树内部每个汇合点挑选继承方案。

我们的目标：**让这个子树里面，所有河流的最终长度的最大值尽可能小**。于是我们可以定义 $f_x$ 代表：以 $x$ 为根的子树内部，能产生的最长河流的最小可能值。

对于 $f_x$，我们同样需要进行分类讨论：

- 如果 $x$ 是源头（叶子节点）：它没有子支流，它的长度就是它到父节点的这条边的长度 $w$。
- 如果 $x$ 是汇合点，有 $k$ 个子支流 $v_1,v_2,\dots,v_k$，$x$ 连向它下游的边权是 $w$；每个子支流 $v_i$ 的子树，最优压制后峰值是 $f_{v_i}$。在汇合点 $x$，我们必须选一个子支流继承这条下游边 $w$，其余支流截止。根据上面的贪心结论，****选当前 $f$ 最小的支流继承下游边，整体峰值最小。****

也就是说：

:::align{center}
$f[x] = w + \min_{v\in son(x)} f[v]$
:::

但是这样我们会发现，$x$ 的所有子节点全部处理完毕，我们才能确定 $f_x$ 的值。只要有一棵子树里面的数据没有处理完，就不能被使用。

正因为如此，我们引入 $cnt_u$：节点 $u$ 还剩下多少个**没有处理完成的子节点**。

- 初始：叶子（源头）没有子节点，`cnt[u]=0`，天然是合法候选；
- 内部汇合点 $u$，$cnt[u]$ 是它的子节点总数；每处理完一个子节点，`cnt[u]--`；
- 当 `cnt[u]==0`：$u$ 的所有子分支全部处理完毕，$f[u]$ 才算完整合法，可以进行上述转移。

然后我们可以设计一个堆的优化思路，从小到大依次取出所有合法候选 $L$，并且记录：当 $L$ 被取出时，还有多少候选比它大，这个数量 $+1$ 就是 $L$ 的排名。

:::align{center}
$rk(L)=q.size()+1$
:::

:::success[堆部分代码]
```cpp
Node h=q.top(); q.pop();
int x=h.x,L=h.L;
cnt[fa[x]]--;
x=fa[x];
if(x&&cnt[x]==0){
    while(x&&f[x]<=L){
        cnt[fa[x]]--;
        if(cnt[fa[x]]==0) x=fa[x];
        else break;
    }
    if(cnt[x]==0&&L<f[x]) q.push({x,f[x]});
}
mp[L]=q.size()+1;

```
:::

取出一个已经完成的候选，它的竞争长度是 $L$，接着，这个子节点处理完了，父节点的待处理计数减一，然后跳到父节点，看父节点是不是所有子节点都处理完了。

如果父节点的 $f[x]$ 比这个 $L$ 还要小，说明这个父节点的候选 $f[x]$ 会被 $L$ 覆盖掉，这个父节点本身不能作为独立候选，它的贡献已经被它的子分支 $L$ 代表了。于是继续向上消耗父节点的父节点的计数，继续往上跳。

跳出向上跳的循环之后，如果 `cnt[x]==0 && L<f[x]`，说明这个父节点是一个独立的、更强的候选，它的 $f[x]$ 比刚才的 $L$ 更大，需要放进堆里参与竞争。然后记录排名。

现在问题就可以转化为查询了。相当于这样：

对于一条目标河流，它的上限是 $dis$：

- 所有候选 $L \le dis$：代表这些分支，我们可以用压制方案，让它们最终长度不超过 $dis$，不会排在它前面；
- 所有候选 $L \gt dis$：无论怎么压制，这个分支的峰值一定大于 $dis$，一定会排在它前面。

所以我们要找：****最大的满足 $L \le dis$ 的那个 $L$，它对应的排名就是答案****。这个过程可以使用 map 解决。

:::success[code2]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+5;
int n,m,fa[N<<1],f[N<<1],dis[N<<1],cnt[N<<1];
struct River{
	string name;
	int pos,len,id;
}a[N];
struct node{
	int v,w;
};
bool cmp(node a,node b){
	return a.w<b.w;
}
vector<node> g[N<<1];
map<int,int> mp;
struct Node{
	int x,L;
	bool operator <(const Node &a)const{
		return L>a.L;	
	};
};
priority_queue<Node> q;
int dfs(int u,int pre){
	fa[u]=pre;
	int mn=1e18;
	for(auto p:g[u]){
		int v=p.v,w=p.w;
		if(v==pre) continue;
		dis[v]=dis[u]+w;
		f[v]=w;
		cnt[u]++;
		mn=min(mn,dfs(v,u));
	}
	if(mn!=1e18) f[u]+=mn;
	return f[u];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>a[i].name>>a[i].pos>>a[i].len;
		a[i].id=i+m;
		g[a[i].pos].push_back({a[i].id,a[i].len});
		g[a[i].id].push_back({a[i].pos,a[i].len});
	}
	for(int i=1,v,w;i<=m;i++){
		cin>>v>>w;
		g[v].push_back({i,w});
		g[i].push_back({v,w});
	}
	dfs(0,0);
	for(int i=m+1;i<=m+n;i++) q.push({i,f[i]});
	while(!q.empty()){
		Node h=q.top();
		q.pop();
		int x=h.x,L=h.L;
		cnt[fa[x]]--;
		x=fa[x];
		if(x&&cnt[x]==0){
			while(x&&f[x]<=L){
				cnt[fa[x]]--;
				if(cnt[fa[x]]==0) x=fa[x];
				else break;
			}
			if(cnt[x]==0&&L<f[x]) q.push({x,f[x]});
		}
		mp[L]=q.size()+1;
	}
	for(int i=1;i<=n;i++){
		auto pos=--mp.upper_bound(dis[a[i].id]);
		cout<<a[i].name<<' '<<pos->second<<'\n';
	}
	return 0;
}

```
:::
