# 前言：
我作为一名蒟蒻，斗胆为 myee 大佬解释一下这题玄学的网络流建图方式，希望能帮助大家理解。
# 正文：
看到此题男生女生类似二分图的东西，以及二分图匹配一样的第一问，外加奇怪的限制，可以想到**网络流(最大流最小割)**。
### 建图理由：
这题的主要限制是所有男生和女生都是一个暧昧关系的男/女主人公，即没有暧昧关系的一对男女不能同时选择，则我们可以把没有暧昧关系的一对男女连一条**容量为 $\infty$ 的边**，这样最小割时一定会割掉该边两端的点中的一个。要选择尽量多的男生和女生，则原点向每个男生连边，每个女生向汇点连边，边被割断则说明他/她被删去。接下来的部分就比较**人类智慧**：要选择尽量多的男生，则删去男生的代价就要比删去女生的代价大 $1$，同时留 $49$ 名男生的方案应劣于留 $50$ 女生，而此题最多多选五十名男生，则最多多出 $50$ 的代价，若普通边容量为 $100$ 即可保证割最少的人。
### 具体建图方案：
原点向表示男生的 $1$ 号点至 $n$ 号点连一条容量为 $101$ 的边。
对补图上的每条边(原图中没有的边)连一条容量为 $\infty$ 的边，表示女生的 $n+1$ 号至 $2n$ 号节点向汇点连一条容量为 $100$ 的边。
### 数学部分：
这是二维二项式反演，我就不误人子弟了，推荐大家去看 myee 的题解。
## 代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=205;
const int M=5005;
const int inf=1e7+5;
const int p=19921228;
int n,k,m,s,t,hd[N],cnt=1;
struct xx{
	int to,w,nx;
}e[M*2];
inline void add(int u,int v,int w){
	++cnt,e[cnt].to=v,e[cnt].w=w,e[cnt].nx=hd[u],hd[u]=cnt;
}
inline void addE(int u,int v,int w){
	add(u,v,w),add(v,u,0);
}
int dep[N];
queue<int> q;
bool bfs(){
	for(int i=1;i<=n;i++) dep[i]=0;
	q.push(s);dep[s]=1;
	while(!q.empty()){
		int u=q.front();
		//printf("333 %d %d %d %d\n",u,hd[u],e[hd[u]].to,e[hd[u]].w);
		q.pop();
		for(int i=hd[u];i;i=e[i].nx){
			int v=e[i].to;
			if(e[i].w&&!dep[v]){
				dep[v]=dep[u]+1,q.push(v);
			}
		}
	}
	return dep[t]==0?0:1;
}
int dfs(int u,int in){
	int now=in;
	if(u==t) return now; 
	int out=0;
	for(int i=hd[u];i&&now;i=e[i].nx){
		int v=e[i].to;
		if(e[i].w&&dep[v]==dep[u]+1){
			int res=dfs(v,min(now,e[i].w));
			e[i].w-=res,e[i^1].w+=res;
			now-=res,out+=res;
		}
	}
	if(!out) dep[u]=0;
	return out;
}
int Dinic(){//网络流板子
	int res=0;
	while(bfs()) res+=dfs(s,inf);
	return res;
}
bool g[55][55];
int c[2505][2505];
void init(){
//由于模数不是质数，只能用递推处理组合数 
	c[0][0]=1;
	for(int i=1;i<=2501;i++){
		c[i][0]=1;
		for(int j=1;j<=i;j++){
			c[i][j]=(c[i-1][j]+c[i-1][j-1])%p;
		}
	}
}
int main(){
	scanf("%d%d%d",&n,&k,&m);
	s=0,t=n*2+1; //源点和汇点 
	int u,v;
	for(int i=1;i<=m;i++){
		scanf("%d%d",&u,&v);
		g[u][v]=1;
	}
	for(int i=1;i<=n;i++) addE(s,i,101),addE(n+i,t,100); 
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			if(!g[i][j]) addE(i,n+j,inf);
		}
	}//以上是建图 
	n=n*2+1;
	int res=Dinic();
	int a1=res%100;
//一个男生101，则男生个数为最大流除以100的余数 
	int a2=res/100-a1;
//女生人数为总删去的人数减去删去的男生人数 
	n=(n-1)>>1;
	a1=n-a1,a2=n-a2;//总人数减去删去的人数 
	printf("%d %d\n",a1,a2);
	init();
	int ans=0;
	for(int i=0;i<=a1;i++){//数学部分计算方案数 
		for(int j=0;j<=a2;j++){
			res=(1ll*c[a1][i]*c[a2][j])%p;
			res=(1ll*res*c[(a1-i)*(a2-j)][k])%p;
			if((i^j)&1) ans=(ans-res+p)%p;
			else ans=(ans+res)%p;
		}
	}
	printf("%d",ans);
	return 0;
}
```
