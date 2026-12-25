[P2223 [HNOI2001] 软件开发](https://www.luogu.com.cn/problem/P2223)

和[餐巾计划问题](https://www.luogu.com.cn/problem/P1251)简直一模一样啊。

### 分析
最大流的题都有一个较显然的特点，就是数据范围很小，而且这题各种地方都在反复提示是最小费用最大流了，于是接下来我将一步一步地讲讲此题的建模方法，在这之前先说一下题目中有一种情况未交代，那就是当天用完的脏毛巾不一定需要当天处理，即可以留到后面再处理。
### 建模
我们先不考虑消毒，建出来一个基础模型，$s$ 为超级源点，$t$ 为超级汇点，将毛巾视为水流，$s$ 连向 $day_i$ 的管道的代价即为买新毛巾的花费 $f$，$day_i$ 连向 $t$ 的管道的代价为 $0$，显然我们这样建图的话所有管道都一定会被流满，即一定不会出现毛巾供应不足的情况，图如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/6wmpbwxh.png)

接下来我们在处理消毒的事情，很容易想到对第 $i$ 天用完的毛巾，我们有 $3$ 种处理方法：

1.将毛巾进行 $A$ 方式处理，即从 $day_i$ 向 $day_{i+a+1}$ 连一条边，流量为 $inf$，花费为 $f_A$，注意这里是向 $day_{i+a+1}$ 连边，因为消毒需 $a$ 天，那么要第 $a+1$ 天才能继续使用，下同。

2.将毛巾进行 $B$ 方式处理，即从 $day_i$ 向 $day_{i+b+1}$ 连一条边，流量为 $inf$，花费为 $f_B$。

3.将脏毛巾留到后面处理，即从 $day_i$ 向 $day_{i+1}$ 连一条边，流量为 $inf$，花费为 $0$，因为这样做不花钱。

现在我们就遇到了第 $1$ 个问题，就是我们的流量不够用了，因为我们的流量需要流向 $t$，还要流向其他点，那么如何解决这个问题呢？

不难发现我们每天的需求其实是一定会被满足的，在此前提下，我们只需控制流向 $t$ 的管道的流量不变，那么我们对 $day_i$ 无论怎么加流都不会影响答案，并且我们发现每天接收毛巾和处理脏毛巾其实是相对独立的，所以很容易想到拆点：

将第 $i$ 天拆为早上 $day_{i,1}$ 和晚上 $day_{i,2}$，其中 $day_{i,1}$ 用于接收毛巾，$day_{i,2}$ 用于处理脏毛巾，我们直接从 $s$ 向 $day_{i,2}$ 连一条流量为 $n_i$，费用为 $0$ 的边，指第 $i$ 天用完的脏毛巾，按上述方式（指上文的 $3$ 种处理方法）向 $day_{i+a+1,1}$，$day_{i+b+1,1}$ 连边，注意这里是连向早上，再向 $day_{i+1,2}$ 连边，注意这里是连向晚上，图如下：

![](https://cdn.luogu.com.cn/upload/image_hosting/m5930qua.png)

接下来就把任务交给最小费用最大流就可以了。
### Code
```cpp
#include<bits/stdc++.h>
#define il inline
#define ll long long
using namespace std;
const int N=100005;
const ll inf=0x3f3f3f3f3f3f3f3f;
int n,s,t,c0,d1,c1,d2,c2;
int cnt,tot=1;
int h[N<<2],ls[N<<2],r[N<<2];
bool vis[N<<2];
ll min_cost,bigflow[N<<2],dis[N<<2];// 记得开 long long
int f[N<<2],to[N<<2],cost[N<<2],nx[N<<2];
ll flow[N<<2],val[N<<2];
int num[N<<2][2];
il int ask(int &u){
	if(!u) u=++cnt;
	return u;
}
il ll mn(ll x,ll y){
	return x<y?x:y;
}
void build(int u,int v,ll w,int c){
	nx[++tot]=h[u];
	h[u]=tot;
	f[tot]=u;
	to[tot]=v;
	val[tot]=w;
	cost[tot]=c;
}
il bool spfa(){
	memset(dis,0x3f,sizeof(dis));
	memset(vis,0,sizeof(vis));
	queue<int>q;
	q.push(s);
	vis[s]=true;
	dis[s]=0;
	bigflow[s]=inf;
	int u;
	while(!q.empty()){
		u=q.front();
		q.pop();
		vis[u]=false;
		for(int i=h[u],v;i;i=nx[i]){
			if(val[i]^flow[i]){
				v=to[i];
				if(dis[v]>dis[u]+cost[i]){
					dis[v]=dis[u]+cost[i];
					bigflow[v]=mn(bigflow[u],val[i]-flow[i]);
					ls[v]=i;
					if(!vis[v]){
						vis[v]=true;
						q.push(v);
					}
				}
			}
		}
	}
	return dis[t]!=inf;
}
il void update(){
	int op=t,pre;
	while(op!=s){
		pre=ls[op];
		flow[pre]+=bigflow[t];
		flow[pre^1]-=bigflow[t];
		op=f[pre];
	}
	min_cost+=bigflow[t]*dis[t];
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);
	cout.tie(nullptr);
	cin>>n>>d1>>d2>>c0>>c1>>c2;
	d1++;// 加 1 是为了方便处理
	d2++;
	for(int i=1;i<=n;i++){
		cin>>r[i];
	}
	s=++cnt;
	t=++cnt;
	for(int i=1,u,v;i<=n;i++){
		u=ask(num[i][0]);// u-晚上 
		v=ask(num[i][1]);// v-早上 
		build(s,u,r[i],0);// s 向晚上连边
		build(u,s,0,0);
		build(s,v,r[i],c0);// s 向早上连边
		build(v,s,0,-c0);
		build(v,t,r[i],0);
		build(t,v,0,0);
		if(i+1<=n){// 延迟处理
			v=ask(num[i+1][0]); 
			build(u,v,inf,0);
			build(v,u,0,0);
		}
		if(i+d1<=n){// A 方式
			v=ask(num[i+d1][1]);
			build(u,v,inf,c1);
			build(v,u,0,-c1); 
		}
		if(i+d2<=n){// B 方式
			v=ask(num[i+d2][1]);
			build(u,v,inf,c2);
			build(v,u,0,-c2); 
		}
	}
	while(spfa()){
		update();
	}
	cout<<min_cost;
	return 0;
}

```
