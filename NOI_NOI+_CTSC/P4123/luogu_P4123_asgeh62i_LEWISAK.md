广告：[myblog](https://www.cnblogs.com/lewisak)

ISAP 代码。

## 题目大意

求对于所有点对的最小割的不同值个数

## 题解

这里要介绍一个新科技，最小割树。

我们注意到最小割会将图分为两个联通块，如果我们把联通块视为子树，最小割视为边，那么你会发现这就是一颗树！

具体实现上，为了方便我们找 $s$ 和 $t$ 分别的联通块，考虑割完后从 $s$ 为起点跑 bfs 求深度后将点按深度排序把不能到达的扔后面，于是 $s$ 的联通块就是左子树，$t$ 所在的联通块就是右子树，在建树时把所有最小割存进 set 里，答案即为 set 的大小。（set 自动去重）

### 代码

```cpp
#include<bits/stdc++.h>
//#define int long long
//↑被卡常力
using namespace std;
namespace kong{bool st;}
namespace zhu{
int n,m,head[1001000],lead[1001000],dep[1001000],gap[1001000],a[1001000],tot=1,inf,yuan[2002000];
set<int> se;
queue<int> q;
struct{
	int nxt,to,w,fr;
}e[2002000];
void add(int u,int v,int w){
	e[++tot]={head[u],v,w,u};
	yuan[tot]=w;
	head[u]=tot;
	e[++tot]={head[v],u,w,v};
	yuan[tot]=w;
	head[v]=tot;
	return;
}
void bfs(int t,int flag){
//flag 为 1 时是正向跑，反之为反向跑（ISAP 需要）
	q.push(t);
	dep[t]=1;
	gap[1]++;
	while(!q.empty()){
		int x=q.front();
		q.pop();
		for(int i=head[x];i;i=e[i].nxt){
			int v=e[i].to,w=e[i].w;
			if(dep[v]==inf&&(flag||w)){
				q.push(v);
				dep[v]=dep[x]+1;
				gap[dep[v]]++;
			}
		}
	}
	return;
}
int dfs(int x,int s,int t,int flow){//ISAP 板子
	if(x==t) return flow;
	int rest=flow;
	for(int i=lead[x];i&&rest;i=e[i].nxt){
		lead[x]=i;
		int v=e[i].to,w=e[i].w;
		if(dep[x]==dep[v]+1&&w>0){
			int k=dfs(v,s,t,min(rest,w));
			rest-=k;
			e[i].w-=k;
			e[i^1].w+=k;
		}
	}
	if(rest){
		gap[dep[x]]--;
		if(!gap[dep[x]]){
			dep[s]=n+1;
		}
		dep[x]++;
		gap[dep[x]]++;
	}
	return flow-rest;
}
int ISAP(int s,int t){
	int ans=0;
	memset(dep,0,sizeof(dep));
	memset(gap,0,sizeof(gap));
	inf=dep[0];
	bfs(t,1);
	while(dep[s]<=n){
		for(int i=1;i<=n;i++){
			lead[i]=head[i];
		}
		ans+=dfs(s,s,t,1e18);
	}
	memset(dep,0x3f,sizeof(dep));//ISAP 求的 dep是错的，要重新求。
	memset(gap,0,sizeof(gap));
	inf=dep[0];
	bfs(s,0);
	return ans;
}
bool cmp(int x,int y){
	return dep[x]<dep[y];
}
void solve(int l,int r){
	if(r==l) return;
//	cout<<a[l]<<" "<<a[r]<<'\n';
	int ans=ISAP(a[l],a[r]),cut=0;
//	for(int i=l;i<=r;i++){
//		cout<<dep[i]<<' ';
//	}
//	cout<<'\n';
	se.insert(ans);
	sort(a+l,a+r+1,cmp);
	for(int i=l;i<=r;i++){//找分割点
		if(dep[a[i]]==inf){
			cut=i;
			break;
		}
	}
	for(int i=1;i<=tot;i++){//最大流会更改边权，记得还原！
		e[i].w=yuan[i];
	}
	solve(l,cut-1);solve(cut,r);
}
string main(){//没有防抄袭，这是 namespace 里的假主函数
	cin>>n>>m;
	for(int i=1;i<=m;i++){
		int u,v,w;
		cin>>u>>v>>w;
		add(u,v,w);
		a[i]=i;
	}
	solve(1,n);
	cout<<se.size()<<'\n';
	return "我们来玩「乙女解剖」的游戏吧";//没有防抄袭，这是 namespace 里的假主函数
}
}
namespace kong{bool ed;double MB(){return (&st-&ed)/1048576.0;}}
signed main(){
	cerr<<zhu::main()<<'\n'<<kong::MB();
}
```
