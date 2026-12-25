## 题面大意
给定一个 $n$ 点 $m$ 边的无向图，判断是否存在一对点 $S$ 和 $F$，使得从 $S$ 点出发有三条除 $S$ 和 $F$ 外没有任何相交的路径，并输出。多组测试数据。
## 解题思路
引理：无向图的 DFS 树没有横叉边。

证明：若一颗有横叉边的生成树为 DFS 树，那么两端点之一一定会沿这条边搜过去，消灭横叉边，存在矛盾，引理得证。

基于这一特殊的性质，不妨在原图上跑一个 DFS 生成树(有根)，并考虑原问题在 DFS 树上的性质。

对于一条返祖边 $(u,v)$，我们称 $(u,v)$ 覆盖了边 $(u',v')$，当且仅当边 $(u',v')$ 在生成树上从 $u$ 到 $v$ 的树链中。

当树上的一条边被两条返祖边覆盖，那么存在这样的路径。

我们分别记两条返祖边为 $(u_1,v_1),(u_2,v_2)$。

不妨设 $u_1$ 的深度小于 $v_1$，$u_2,v_2$ 同理，且 $u_1$ 深度小于 $u_2$。

接下来定义 $lca(v_1,v_2)$ 为 $v_1,v_2$ 的 LCA。

观察样例不难得出，存在的三条路径，一定构成形如一个简单环中加了一条链的子图。

那么根据上面的描述，我们可以得到一个环：

从 $lca(v_1,v_2)$ 到 $u_1$，再到 $u_2$，下到 $v_2$，最后返回 $lca(v_1,v_2)$。

同时环中间加了一条从 $lca(v_1,v_2)$ 到 $u_2$ 的链。

这与我们观察三条路径得到的性质相同。

于是，“当树上的一条边被两条返祖边覆盖，那么存在这样的路径”得证，同时我们也确定了三条路径上的点。

共同起点为 $lca(v_1,v_2)$，共同重点为 $u_2$。

三条路径分别如下：

- 从 $lca(v_1,v_2)$ 沿树边跳到 $u_2$。

- 从 $lca(v_1,v_2)$ 沿树边下到 $v_1$，沿返祖边到 $u_1$，再沿树边下到 $u_2$。

- 从 $lca(v_1,v_2)$ 沿树边下到 $v_2$，沿返祖边到 $u_2$。

这样就做完了，输出答案即可。

时间复杂度 $O(n+m)$，可以通过本题。

双倍经验：[CF521E](/problem/CF521E)
## 参考代码

```cpp
#include<algorithm>
#include<iostream>
#include<cstring>
#include<vector>
using namespace std;
const int N=1e6+10;
struct node{
	int to,nxt;
}edge[N];
int head[N];
int cnt;
void add(int u,int v){
	edge[++cnt]={v,head[u]};
	head[u]=cnt;
}
int fa[N],tu[N],tv[N],dep[N];
bool vst[N],used[N];
struct ccf{
	int l,r;
};
int get_lca(int x,int y){
	if(dep[x]<dep[y]) swap(x,y);
	while(dep[x]>dep[y]) x=fa[x];
	if(x==y) return x;
	while(x!=y) x=fa[x],y=fa[y];
	return x; 
}
void get_ans(int u1,int v1,int u2,int v2){
	vector<ccf> ans1,ans2,ans3,tmp;
	if(dep[u1]>dep[v1]) swap(u1,v1);
	if(dep[u2]>dep[v2]) swap(u2,v2);
	int lca=get_lca(v1,v2);
	for(int i=lca;dep[i]>max(dep[u1],dep[u2]);i=fa[i]){
		ans1.push_back({i,fa[i]});
	}
	for(int i=v1;dep[i]>dep[lca];i=fa[i]){
		ans2.push_back({fa[i],i});
	}
	reverse(ans2.begin(),ans2.end());
	for(int i=v2;dep[i]>dep[lca];i=fa[i]){
		ans3.push_back({fa[i],i});
	}
	reverse(ans3.begin(),ans3.end());
	ans2.push_back({v1,u1}),ans3.push_back({v2,u2});
	if(dep[u1]<dep[u2]){
		cout<<lca<<" "<<u2<<'\n';
		for(int i=u2;dep[i]>dep[u1];i=fa[i]){
			tmp.push_back({fa[i],i});
		}
		reverse(tmp.begin(),tmp.end());
		for(int i=0;i<tmp.size();i++){
			ans2.push_back(tmp[i]);
		}
	}else{
		cout<<lca<<" "<<u1<<'\n';
		for(int i=u1;dep[i]>dep[u2];i=fa[i]){
			tmp.push_back({fa[i],i});
		}
		reverse(tmp.begin(),tmp.end());
		for(int i=0;i<tmp.size();i++){
			ans3.push_back(tmp[i]);
		}
	}
	cout<<ans1.size()+1<<" ";
	for(int i=0;i<ans1.size();i++){
		cout<<ans1[i].l<<" ";
	}
	cout<<ans1[ans1.size()-1].r<<'\n'<<ans2.size()+1<<" ";
	for(int i=0;i<ans2.size();i++){
		cout<<ans2[i].l<<" ";
	}
	cout<<ans2[ans2.size()-1].r<<'\n'<<ans3.size()+1<<" ";
	for(int i=0;i<ans3.size();i++){
		cout<<ans3[i].l<<" ";
	}
	cout<<ans3[ans3.size()-1].r<<'\n';
}
bool flag;
void dfs(int x,int last){
	vst[x]=used[x]=true;
	fa[x]=last;
	dep[x]=dep[last]+1; 
	if(flag) return;
	for(int i=head[x];i!=-1;i=edge[i].nxt){
		if(edge[i].to==last) continue;
		if(!vst[edge[i].to]){
			dfs(edge[i].to,x);
		}else if(used[edge[i].to]){
			int pos=x;
			while(pos!=edge[i].to){
				if(tu[pos]&&tv[pos]){
					get_ans(tu[pos],tv[pos],x,edge[i].to);
					flag=true;
					return;
				}else{
					tu[pos]=x;
					tv[pos]=edge[i].to;
				}
				pos=fa[pos];
			}
		}
		if(flag) return;
	}
	used[x]=false;
}
int t,n,m;
int main(){
	ios::sync_with_stdio(false);
	cin>>t;
	while(t--){
		cin>>n>>m;
		for(int i=1;i<=n;i++){
			head[i]=-1;
			vst[i]=used[i]=tu[i]=tv[i]=0; 
		}
		cnt=flag=0;
		while(m--){
		int uu,vv;
			cin>>uu>>vv;
			add(uu,vv);
			add(vv,uu);
		}
		for(int i=1;i<=n;i++){
			if(!vst[i]) dfs(i,0);
		}
		if(!flag) cout<<"-1\n";	
	}
	return 0;
}
```
[本代码可以通过洛谷评测。](https://www.luogu.com.cn/record/181191884)

Written by [toolong114514](https://www.luogu.com/user/477821) on 2024/10/10.
