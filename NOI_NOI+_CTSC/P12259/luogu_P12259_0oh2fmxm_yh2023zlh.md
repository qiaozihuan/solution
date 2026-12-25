不错的思维题，很纯粹。

---

既然求异或的最大值，很容易想到线性基。

也就是我们需要构造一些数，让线性基无限制地选择。

感性上来说，“无限制”与题目的“图上路径”的数学结构很适配，这让我们坚信思路没错。于是考虑发掘后者性质。

若是从一个节点出发，走一个环再回来，不会影响路径的连续性。而且走到联通块内任意一个环，再沿原路走回来，贡献只有环上权值异或和。

于是可以先把所有环的权加入线性基。这满足“无限制”。

但是环的数量可能很大（指数级），怎么加入线性基呢？我们尝试先 dfs，跑出一个 XOR 生成树，然后令节点 $i$ 与起点的路径权值为 $dis_i$。再看问题，如果 dfs 过程中，$i$ 的出边碰到某个已经遍历过的节点 $j$，显然 $start \to i \to j \to start$ 会构成环，可以把这个环的权（$dis_i ⊕ dis_j ⊕ w_{edge}$）加入线性基。

神奇的是，我们发现这样片面的 dfs 可以找出所有的环。一个环总能被拆成若干个这样的环的。得益于异或的性质，重叠部分会抵消，而这个大环一旦被拆成小环，再把它加入线性基就没意义了。

首先若其经过点 $1$：
![](https://cdn.luogu.com.cn/upload/image_hosting/yolsat02.png)

不经过：
![](https://cdn.luogu.com.cn/upload/image_hosting/k16ell0n.png)

处理完所有环的权值，我们用 $O(n^2)$ 枚举 $i$ 和 $j$ 两个点，用 $dis_i⊕dis_j$ 在线性基中查找答案（这是两点间的一条链权）。

为什么任意一条链都行？若别的链更优，我们选择的链可以异或上这两条链构成的环的权，于是矛盾，所有链一样优。

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e5+7;
int n,m,u,v,idx,head[N],to[N*2],last[N*2];
ll w,edge[N*2],p[64],dis[N],ans;
int vis[N];
vector<int> f;
void add(int u,int v,ll w){
	++idx;
	to[idx]=v,last[idx]=head[u],head[u]=idx,edge[idx]=w;
}
void insert(ll x){
	for(int i=63;i>=0;i--){
		if(!(x>>i&1)) continue;
		if(!p[i]){p[i]=x;return;}
		else x^=p[i];
	}
}
ll ask(ll x){
	for(int i=63;i>=0;i--){
		x=min(x,x^p[i]);
	}
	return x;
}
void dfs(int u,int s){
	vis[u]=s,f.push_back(u);
	for(int i=head[u];i;i=last[i]){
		if(vis[to[i]]) insert(dis[u]^edge[i]^dis[to[i]]);
		else dis[to[i]]=dis[u]^edge[i],dfs(to[i],s);
	}
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		cin>>u>>v>>w;
		add(u,v,w),add(v,u,w);
	}
	if(m==0) return cout<<-1,0;
	ans=1e18+7;
	for(int i=1;i<=n;i++){
		if(vis[i]) continue;
		dfs(i,i);
		for(int j=0;j<f.size();j++){
			ans=min(ans,ask(dis[f[j]])),insert(dis[f[j]]);
		}
		f.clear();
		for(int j=0;j<64;j++) p[j]=0;
	}
	cout<<(ans==1e18+7?-1:ans);
	return 0;
}
```
这个 $O(n^2)$ 的枚举看起来可以优化。实际上，最小线性基有一个性质：$f(x⊕y)=f(x)⊕f(y)$。为什么？
> 逐位考虑，若我们能证明最高一位两种的决策都是一样的，那问题就会递降成子问题。
>
> 若 $x,y$ 这位都是 $0$，就都不会取线性基上的这个值。$x⊕y$ 也不会。
>
> 若 $x,y$ 这位有一个是 $1$，就会触发决策，那 $x⊕y$ 也会触发决策，整体异或和仍不变。
>
> 若两者都为 $1$，那就都会触发，整体相当于没有异或，且 $x⊕y$ 本来就没有触发。

于是可以处理出所有的 $f(dis_i)$，建出字典树，再依次枚举出最小值。
