看到这个题：诶这不是裸分数规划题吗？唉呀妈呀这个 check 我怎么只会平方做法啊

想了一下怎么优雅地 check，于是就有了一个比 $\text{\color{black}{Z}\color{red}{houJK}}$ 大爷不知道垃圾到哪里去的点分治做法

然而我的代码相当依赖数据的随机性，因为我的卡常方式都是针对数据的一些特殊性的qwq

首先分数规划的一般解法就是二分答案，考虑二分答案 $x$ ，如果答案 $x$ 可行，则满足：

$$\sum a_i-x\sum b_i \le0$$

于是我们令一个点的点权为 $a-xb$ ，则我们需要寻找一条长度为  $m$ 的权值和小于等于 $0$ 的路径

树上路径？立马想到点分治

点分治时记录分治中心到一个点长度为 $len$ 的路径权值和的最小值然后再一个个匹配就可以了

但是点分治并不能非常舒服地跑过这个题，我们需要一定的卡常数，这里列举几个比较通用的在这个题的卡常方式：

$1.$ 因为点分治时我们要不停地寻找分治中心，我们可以在第一次分治时找一次，然后之后的点分治利用第一次记录下来的分治顺序数组直接做

$2.$ 找到一组可行的路径时就立马退出

$3.$ 依赖数据随机性，缩小二分上界

$4.$ 如果一个点到分治中心的距离就大于了 $m$ ，立刻退出

加上这些卡常就可以通过这个题了qwq，于是代码就长得非常丑陋

```cpp
#include<bits/stdc++.h>
#define INF 2147483647
#define LLINF 9223372036854775807
#define LL long long
using namespace std;
int inline read(){
    int num=0,neg=1;char c=getchar();
    while(!isdigit(c)){if(c=='-')neg=-1;c=getchar();}
    while(isdigit(c)){num=(num<<3)+(num<<1)+c-'0';c=getchar();}
    return num*neg;
}
const int maxn=200010;
const float eps=1e-3;
int n,m,f[maxn],ans,head[maxn],cnt;
float a[maxn],b[maxn],val[maxn],ANS;
struct Edge{
	int nxt,to;
}edge[maxn<<1];
void add_edge(int x,int y){
	edge[++cnt].nxt=head[x];edge[cnt].to=y;head[x]=cnt;	
}
float Min(float x,float y){
	return x<y?x:y;
}
void dfs(int x,int fa){
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].to;if(v==fa)continue;
		double val=(a[x]+a[v])/(b[x]+b[v]);
		if(val<ANS)ANS=val;dfs(v,x);
	}
}
void chk(int x,int fa){
	f[x]=1;
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].to;if(v==fa)continue;chk(v,x);
		ans=max(ans,f[x]+f[v]);f[x]=max(f[x],f[v]+1);
	}
}
int rt,size[maxn],used[maxn],vis[maxn],flg,line[maxn],top,dfn[maxn],tot,com;float s[maxn];
void getrt(int x,int fa,int sum){
	f[x]=0;size[x]=1;
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].to;if(v==fa||used[v])continue;
		getrt(v,x,sum);size[x]+=size[v];f[x]=max(f[x],size[v]);
	}f[x]=max(f[x],sum-size[x]);if(f[x]<f[rt])rt=x;
}
void getsize(int x,int fa){
	size[x]=1;
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].to;if(v==fa||used[v])continue;
		getsize(v,x);size[x]+=size[v];
	}
}float test;
void getans(int x,int fa,int dep,float sum){
	if(dep>m)return; 
	if(m-dep>=1&&vis[m-dep])
		if(s[m-dep]+sum<=0)flg=1;
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].to;if(v==fa||used[v])continue;
		getans(v,x,dep+1,sum+val[v]);
	}
}
void add(int x,int fa,int dep,float sum){
	if(dep>m)return;
	if(!vis[dep])vis[dep]=1,line[++top]=dep,s[dep]=sum;
	else s[dep]=Min(s[dep],sum);
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].to;if(v==fa||used[v])continue;
		add(v,x,dep+1,sum+val[v]);
	}
}
void solve(int x){
	used[x]=1;
	for(int i=head[x];i;i=edge[i].nxt){
		int v=edge[i].to;if(used[v])continue;
		getans(v,x,2,val[v]+val[x]);add(v,x,1,val[v]);
	}for(int i=1;i<=top;i++)vis[line[i]]=0;top=0;
	if(!com){
		for(int i=head[x];i;i=edge[i].nxt){
			int v=edge[i].to;if(used[v])continue;
			rt=0;getsize(v,x);getrt(v,x,size[v]);dfn[++tot]=rt;solve(rt);
		}
	}
}
bool check(float x){
	memset(used,0,sizeof(used));flg=0;
	for(int i=1;i<=n;i++)val[i]=a[i]-b[i]*x;
	if(!dfn[tot]){f[0]=INF;getrt(1,0,n);dfn[++tot]=rt;solve(rt);}
	else{for(int i=1;i<=tot;i++){if(flg)break;solve(dfn[i]);}}com=1;return flg;
}
float tmpa[maxn],tmpb[maxn];
void work(){
	memset(f,0,sizeof(f));
	for(int i=1;i<=n;i++)tmpa[i]=a[i],tmpb[i]=b[i];
	sort(tmpa+1,tmpa+n+1);sort(tmpb+1,tmpb+n+1);
	double suma=0,sumb=0;
	for(int i=n;i>=n-m;i--)suma+=tmpa[i];
	for(int i=1;i<=m;i++)sumb+=tmpb[i];
	float l=0,r=suma/sumb;s[0]=-INF;
	while(r-l>=eps){
		float mid=(l+r)/2.0;test=mid;
		if(check(mid))r=mid;else l=mid;
	}printf("%.2lf",l);
}
int main()
{
	n=read();m=read();m++;
	for(int i=1;i<=n;i++)a[i]=read();
	for(int i=1;i<=n;i++)b[i]=read();
	for(int i=1;i<n;i++){
		int x=read(),y=read();
		add_edge(x,y);add_edge(y,x);
	}if(m==2){ANS=INF;dfs(1,0);printf("%.2lf",ANS);return 0;}
	chk(1,0);if(ans<m)printf("-1");else work();return 0;
}
```
