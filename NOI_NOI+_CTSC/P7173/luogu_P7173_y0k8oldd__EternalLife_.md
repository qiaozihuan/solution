由于 SSP 的每一步都要求解残量网络中的最短路，导致其无法直接求有负圈的费用流。而上下界网络流又稍显困难，且效率不高，有没有既易理解、代码好些，实际效率又高的算法呢？

有的！这就是本文将要讲解的 Cost Scaling 算法。下文以 CS 算法代称。
## 介绍
CS 算法一般用于求解最小费用循环流和最小费用固定流问题，其核心思路是先允许一定费用误差，然后逐步缩小误差。
## 一些定义与引入
### 超额流量
对于每个点 $v$，定义超额流量 $ex_v$ 表示流入 $v$ 的流量减去流出 $v$ 的流量，则
+ $ex_v>0$，则点 $v$ 有多余的流量，需要推出去。
+ $ex_v<0$，则点 $v$ 还缺流量，需要接收其他流量。
+ $ex_v=0$，则点 $v$ 暂时满足流量守恒。

如果最终的 $ex_v$ 都等于 $0$，则说明流合法。

如果要求解的是最小费用固定流问题，则需初始化 $ex_s=F,ex_t=-F$。
### 势能与约化费用
由于 CS 需要通过缩小误差来得到答案，那么调整费用肯定是不可避免的，为了避免调整对答案带来的影响，我们引入势能 $p_v$，然后定义约化费用为
$$
\bar{c}(u,v)=c(u,v)+p_u-p_v
$$
这样，在后续调整中，势能会改变单条边和路径的约化费用，但同起点、同终点的路径之间，约化费用差等于原费用差，且环费用完全不变。
### $\varepsilon-$ 最优
定义如果残量网络中的每条边都满足
$$
\bar{c}(u,v)\geq -\varepsilon
$$
那么称当前流是 $\varepsilon-$ 最优，最终达到 $\varepsilon<\frac{1}{n}$ 时，我们便找到了最优方案。
:::info[证明]
假设最终流不是最优的。那么一定存在一个负费用残量环。考虑任意一个简单残留环。由于当前流是 $\varepsilon-$ 最优的，故每条边满足
$$
\bar{c}\geq -\varepsilon
$$
所以整个环的约化费用满足
$$
\sum_{c\in cycle}\bar{c}(e)\geq -n\varepsilon
$$
当 $\varepsilon<\frac{1}{n}$ 时，$-n\varepsilon>-1$，故不存在负费用残留环，与命题矛盾。
:::
在代码实现中，我们将每条边的费用乘以 $n+1$，以此来避免浮点运算。

一般初始化为 $\max |cost_e|$。

## 算法过程
其实主要是两个过程。
### Push
如果某条残量边 $u\rightarrow v$ 满足 $\bar{c}<0$，那么沿它发送一单位流，会使得总费用下降，我们称其为可推进边。而如果这条边又恰好满足 $ex_u>0$，则可以将超额流量沿这条边推出
$$
f=\min(ex_u,cap(u,v))
$$
的单位流量，然后更新一下 $ex_u,ex_v$ 和残量容量。

这样一次可以推很多流，因为只要 $u$ 有多余流量，边还有残量且边的约化费用为负，那么沿它推任何不超过上述限制的流量，都会让费用下降。因此不需要像最短路增广那样每次只发送一条路径上的瓶颈流，这也是 CS 算法高效之处。
### Relabel
假设某个点 $u$ 满足 $ex_u>0$，且它的所有残量出边都满足 $\bar{c}(u,v)\geq 0$，则此时只能改变 $u$ 的势能，使得有边可以推进，即
$$
\delta=\min_{(u,v)为残留边} \bar{c}(u,v),p_u\leftarrow p_u-(\delta+\varepsilon)
$$
以上两个过程称为一次 refine，具体实现如下：
```
ll get(int u,int i){
	return e[i].cost+p[u]-p[e[i].to];
}
void push(int u,int i,ll f){
	e[i].cap-=f; e[i^1].cap+=f;
	ex[u]-=f; ex[e[i].to]+=f; 
}
void refine(ll eps){
	for(int u=1;u<=n;u++){
		for(int i=head[u];i;i=e[i].next){
			if(e[i].cap>0&&get(u,i)<0) push(u,i,e[i].cap);
		}
	}
	fill(vis+1,vis+n+1,0);
	queue<int> q;
	for(int u=1;u<=n;u++){
		if(ex[u]>0) q.push(u),vis[u]=1;
	}
	memcpy(cur,head,sizeof(int)*(n+1));
	while(!q.empty()){
		int u=q.front(); q.pop();
		vis[u]=0;
		while(ex[u]>0){
			bool pushed=0;
			while(cur[u]){
				int i=cur[u];
				if(e[i].cap>0&&get(u,i)<0){//有推进边，则Push
					int v=e[i].to;
					ll od=ex[v];
					ll f=min(ex[u],e[i].cap);
					push(u,i,f);
					pushed=1;
					if(od<=0&&ex[v]>0&&!vis[v]) q.push(v),vis[v]=1;
					if(!e[i].cap) cur[u]=e[i].next;
					if(!ex[u]) break;
				}
				else cur[u]=e[i].next;
			}
			if(!ex[u]) break;
			if(!pushed){//若无可推进边，则Relabel
				ll mi=LLONG_MAX;
				for(int i=head[u];i;i=e[i].next){
					if(e[i].cap>0) mi=min(mi,get(u,i));
				}
				p[u]-=mi+eps; cur[u]=head[u];
			}
		}
	}
}
```
很好理解吧。
### 减小 $\varepsilon$
当一个阶段经过 Push 和 Relabel 操作后，满足任意 $ex_u=0$，则缩小 $\varepsilon$，一般都是减半处理。当然你减多少都可以，但不一定会使得代码效率更高，因为有可能要做更多 Push 和 Relabel。
## 时间复杂度
在询问 AI 关于 CS 算法的信息时，deepseek 提到标准 Goldberg–Tarjan 的 push-relabel 版 cost scaling 在整数费用下通常写成：
$$
O(nm\log(nC))
$$

不过我只能分析出一个比较松的上界 $O(n^2m\log(nC)$。
## 回到本题
现在知道了如何用 CS 算法求最小费用循环流，那如何最小费用流呢？有两个办法：
1. 先用最大流算法求出最大流，然后跑 CS。
2. 连一条从 $t$ 向 $s$ 的边，$cap(t,s)=\sum_e cap_e$，$cost(t,s)=-(\sum_e cap_e|cost_e|+1))$。

由于 CS 算法本身的性质，有没有负圈都可以直接跑，这里给出方法 $2$ 的代码实现：
:::success[287ms]
```
#include<bits/stdc++.h>
#define endl '\n'
using namespace std;
using ll=long long;
const int maxn=1e5+10;
int n,m,s,t;
struct node{
	int to,next;
	ll cap,cost;
}e[maxn*2];
int head[maxn],cur[maxn],tot=1;
ll p[maxn],ex[maxn];
void adde(int u,int v,ll cap,ll cost){
	e[++tot]={v,head[u],cap,cost};
	head[u]=tot;
}
void add(int u,int v,ll cap,ll cost){
	adde(u,v,cap,cost); adde(v,u,0,-cost);
}
ll get(int u,int i){
	return e[i].cost+p[u]-p[e[i].to];
}
void push(int u,int i,ll f){
	e[i].cap-=f; e[i^1].cap+=f;
	ex[u]-=f; ex[e[i].to]+=f; 
}
bool vis[maxn];
void refine(ll eps){
	for(int u=1;u<=n;u++){
		for(int i=head[u];i;i=e[i].next){
			if(e[i].cap>0&&get(u,i)<0) push(u,i,e[i].cap);
		}
	}
	fill(vis+1,vis+n+1,0);
	queue<int> q;
	for(int u=1;u<=n;u++){
		if(ex[u]>0) q.push(u),vis[u]=1;
	}
	memcpy(cur,head,sizeof(int)*(n+1));
	while(!q.empty()){
		int u=q.front(); q.pop();
		vis[u]=0;
		while(ex[u]>0){
			bool pushed=0;
			while(cur[u]){
				int i=cur[u];
				if(e[i].cap>0&&get(u,i)<0){
					int v=e[i].to;
					ll od=ex[v];
					ll f=min(ex[u],e[i].cap);
					push(u,i,f);
					pushed=1;
					if(od<=0&&ex[v]>0&&!vis[v]) q.push(v),vis[v]=1;
					if(!e[i].cap) cur[u]=e[i].next;
					if(!ex[u]) break;
				}
				else cur[u]=e[i].next;
			}
			if(!ex[u]) break;
			if(!pushed){
				ll mi=LLONG_MAX;
				for(int i=head[u];i;i=e[i].next){
					if(e[i].cap>0) mi=min(mi,get(u,i));
				}
				p[u]-=mi+eps; cur[u]=head[u];
			}
		}
	}
}
void costScaling(){
	ll mx=1;
	for(int i=2;i<=tot;i++) mx=max(mx,llabs(e[i].cost));
	ll eps=1;
	eps=mx;
	while(eps>0) refine(eps),eps>>=1;
}
int u[maxn],v[maxn];
ll cap[maxn],cost[maxn];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>s>>t;
	ll sum1=0,sum2=0;
	for(int i=1;i<=m;i++) cin>>u[i]>>v[i]>>cap[i]>>cost[i],sum1+=cap[i],sum2+=cap[i]*abs(cost[i]);
	vector<int> id;
	for(int i=1;i<=m;i++) id.push_back(tot+1),add(u[i],v[i],cap[i],cost[i]*(n+1));
	int ed=tot+1;
	add(t,s,sum1+1,-(sum2+1)*(n+1));
	costScaling();
	cout<<sum1+1-e[ed].cap<<" ";
	ll c=0;
	for(int i=1;i<=m;i++){
		ll used=cap[i]-e[id[i-1]].cap;
		c+=used*cost[i];
	}
	cout<<c;
 	return 0;
}

```
:::
其实实现的比较劣质，但已经比普通上下界网络流快了好几倍了。
