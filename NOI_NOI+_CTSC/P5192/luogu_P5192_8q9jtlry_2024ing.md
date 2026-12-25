##### 上下界网络流介绍

在普通网络基础上，\
为每条边设置容量上界 $c(u,v)$ 和下界 $b(u,v)$。

###### 无源汇可行流

考虑让所有边流满下界，然而未必平衡。\
于是建立差网络（不存在下界，同正常网络）$G'$，对于任意 $(u,v)\in E,c'(u,v)=c(u,v)-b(u,v)$。\
思考在 $G'$ 里进行适当的调整以保证平衡。

我们的需求是，对于差网络构造一个可行流 $f^\star$，\
使得差网络中每个节点的 $\Delta(u)=\sum_{(v,u)\in E} f(v,u)-\sum_{(u,v)\in E} f(u,v)$ 符合我们的要求（合法的 $\Delta$ 值根据下界网络求得）。\
考虑分讨。

1. $\Delta=0$。
   不做处理。
2. $\Delta<0$。
   考虑当前想要一个出度更大的流。\
   建立虚拟源点 $S'$ 向 $u$ 连一条容量为 $|\Delta|$ 的附加边。\
   这样去除附加边后即满足条件。
3. $\Delta >0$。
   同理。\
   建立虚拟汇点 $T'$，从当前点向其连一条容量为 $\Delta$ 的附加边。

> 对于下界网络求 $\Delta$：\
> 需要出度更大的流，意味着下界网络中入度更大。\
> 显然对于一条下界网络中的边 $(u,v)$，应将 $\Delta(u)$ 加上 $c(u,v)$，将 $\Delta(v)$ 减去 $c(u,v)$。

最终合法当且仅当所有附加边满流。

> 实现上，无需建立下界网络，同时也只需判定一侧的附加边即可。\
> 判满流？$c_f(u,v)=0$？\
> 其实可以直接判跑出的最大流是否等于所建边的容量和。

###### 有源汇可行流

问题在于，我们不知道 $s$ 和 $t$ 在差网络中相当于要额外给多少。\
然而我们拥有人类智慧，考虑连一条 $t\to s$，且上下界为 $[0,\infty)$ 的边。\
显然这一定平衡，可以直接套上面的板子。\
显然，其流量等于 $t\to s$ 这条边上的流量。

###### 有源汇最大流

显然存在最大流当且仅当存在可行流。\
考虑先跑可行流。\
跑完后，残量网络对应的流就已经能够使得原图平衡。\
然而，由于源点和汇点不同，跑可行流时的最大流未必跑出了实际最优解。\
于是，我们就删掉所有附加边，然后在保留了原来可行流的图中再跑一次最大流。\
两次加和即为答案。

> 实现时只需删去源汇之间的边即可。\
> 其余附加边由于没有流的去向所以对算法并没有影响。
>
> 为了便于实现，一般选择在建好差网络，连好附加边后在去连接源汇。\
> 由于其下界设为了零故不会影响下界网络和差网络上的附加边。

###### 有源汇最小流

同上，考虑第二次从 $t$ 到 $s$ 反向求最大流将多余的退回去。\
可行减退回即为答案。

###### 上下界最小费用可行流

考虑方法同上。\
先统计下界满流费用，\
然后在建好额外边的差网络上跑最小费用最大流即可。

> 不保证所得为最大流。

##### 时间复杂度 & 正确性证明

时间复杂度同 Dinic。\
应当对于普通网络约为 $O(|V|^2|E|)$。

正确性实际上是由代码本身的思想决定的。\
对于修正后的可行流进行调整，从而求得特定性质的流。\
其实就是一个贪心的思想。

##### [模板题代码实现](https://www.luogu.com.cn/problem/P5192)

形式化题意：\
对于一个初始为全零的序列进行 $n$ 次操作。\
第 $i$ 次操作要求将第 $j$ 个数增加一个 $[L(i,j),R(i,j)]$ 区间内的数，且这次操作总增量不得超过 $D(i)$。\
要求完成操作后第 $i$ 个数不小于 $G(i)$。\
最大化操作后序列和。

~~这和网络流有关系？~~\
增量区间很明显的提示我们：这题是一道上下界网络流。\
怎么刻画这个限制呢？\
还有一个总增量的限制，大概是用边权限制。

> 考虑对于每次操作和每个数都建一个点。\
> 源点向操作连边 $[0,D(i)]$。\
> 操作和数字间连边 $[L(i,j),R(i,j)]$。\
> 数字和汇点间连边 $[G(i),\infty)$。\
> 跑最大流即可。

注意到题面中“同一天中输入的少女编号可能有重复，此时每个限制分别对应一次独立的拍摄，应当分别满足，互不影响”。\
显然，我们直接建边即可，无需特殊处理。

```cpp
#include<bits/stdc++.h>
#define Day(x) (x)
#define Num(x) (x+1+n)
#define _S (0)
#define _T (n+m+1)
#define S (n+m+2)
#define T (n+m+3)
using namespace std;
typedef int ll;
const int N=1378,M=4e5+7; const ll inf=1e9;
int n,m,h[N],ont; ll Delta[N]; struct star{int v,nxt; ll w;} o[M<<2];
inline void _Link(int u,int v,ll w){o[++ont]={v,h[u],w},h[u]=ont;}
inline void Link(int u,int v,ll b,ll c){Delta[v]-=b,Delta[u]+=b; _Link(u,v,c-b),_Link(v,u,0);}
namespace _Dinic{
	queue<int> q; int dis[N],cur[N],s,t;
	ll dfs(int u,ll f){
		ll sum=0,tmp;
		if(u==t) return f;
		for(int _=cur[u],v;~_&&f>0;_=o[_].nxt) if(o[_].w>0&&dis[u]+1==dis[v=o[_].v]){
			cur[u]=_,tmp=dfs(v,min(f,o[_].w)),sum+=tmp,o[_].w-=tmp,o[_^1].w+=tmp,f-=tmp;
		}
		return sum;
	}
	ll Dinic(int _s,int _t){
		int u; ll flow=0; s=_s,t=_t;
		while(true){
			for(int i=0;i<=T;i++) dis[i]=1e9+7,cur[i]=h[i];
			dis[s]=0,q.push(s);
			while(!q.empty()){
				u=q.front(),q.pop(); 
				for(int _=h[u],v;~_;_=o[_].nxt) if(dis[v=o[_].v]==1e9+7&&o[_].w>0) q.push(v),dis[v]=dis[u]+1;
			}
			if(dis[t]==1e9+7) return flow; else flow+=dfs(s,inf);
		}
	}
}
using _Dinic::Dinic;
int main(){
	ll x,flg,tmp; 
	while(scanf("%d%d",&n,&m)!=EOF){
		ont=-1,flg=0; for(int i=0;i<=T;i++) h[i]=-1,Delta[i]=0;
		for(int i=0;i<m;i++) scanf("%d",&x),Link(Num(i),_T,x,inf);
		for(int i=1,c,d,l,r;i<=n;i++){
			scanf("%d%d",&c,&d),Link(_S,Day(i),0,d);
			while(c--) scanf("%d%d%d",&d,&l,&r),Link(Day(i),Num(d),l,r);
		}
		for(int i=0;i<=_T;i++) if(Delta[i]>0) flg+=Delta[i],Link(i,T,0,Delta[i]); else if(Delta[i]<0) Link(S,i,0,-Delta[i]); 
		Link(_T,_S,0,inf);
		if((tmp=Dinic(S,T))<flg) puts("-1\n"); else o[ont].w=o[ont-1].w=0,printf("%d\n\n",Dinic(_S,_T)+tmp);
 	} 
	return 0;
}
```
