我们 JSOI 的祖传 JYY 怎么没了。

---

~~这玩意居然是上下界网络流吗，我以为高斯消元神秘拓展呢。~~

为了方便，记身价下限、身价上限、出道届数、退役届数分别为 $L_i,R_i,S_i,T_i$（特别的，赖着不走的记 $T_i=m+1$。）

首先为了体现这个上下界，我们直接猜测建图里选手对应了一条边，流量上下界直接对应了 $L_i,R_i$。

我们先考虑如何判断有无解，建图如下：

+ 建 $m+2$ 个点分别代表比赛 $0$ 到 $m+1$，记作 $M_i$，再建源汇点 $s,t$。

+ $\forall1\le i\le m$，如果 $a_i>0$，建边 $s\to M_i$ 上下界均为 $a_i$ 表示这里有 $a_i$ 的钱进来比赛了；如果 $a_i<0$，建边 $M_i\to t$ 上下界均为 $|a_i|$ 表示在这里有 $|a_i|$ 的钱跑路了。

+ $M_0$ 和 $M_{m+1}$ 站中间串两边，分别有 $s\to M_0,s\to M_{m+1},M_0\to t,M_{m+1}\to t$，上下界为 $[0,+\infty)$ 表示不做特殊限制。

+ 每个选手连边 $S_i\to T_i$ 上下界 $[L_i,R_i]$，表示从 $S_i$ 进来的钱有一部分跑到 $T_i$ 去了。

然后跑有源汇上下界可行流即可。（其实就是连 $t\to s$ 上下界 $[0,+\infty)$ 然后无源汇）

---

于是现在有解，我们要求出每个选手的实际上下界。也就是求这个选手对应边的流量最大最小值。边不好搞，建两个新点 $u_i,v_i$，$S_i\to T_i$ 拆成 $S_i\to u_i,v_i\to T_i$，以 $v_i$ 为源点，$u_i$ 为汇点求上下界最大最小流。

这里可以偷个懒，每个选手的建边都是 $S_i\to u_i\to v_i\to T_i$，这样只要保存跑完第一次可行流的图就可以不用重新建图，直接覆盖。

复杂度不管了反正能过。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int inf=1e15;
const int maxn_e=3000,maxn_v=1000;
struct edge{
	int id,to,lm,pr;
}e[maxn_e+5],ee[maxn_e+5];
int lr[maxn_v+5],tote,S,T,mxv,dt[maxn_v+5],ans;
void ade(int x,int y,int z){
	++tote;e[tote]=edge{x,y,z,tote+1};
	++tote;e[tote]=edge{y,x,0,tote-1};
}
void initg(){
	for(int i=1;i<=mxv;++i){
		lr[i]=0;
		if(dt[i]>0)ade(S,i,dt[i]),ans+=dt[i];
		if(dt[i]<0)ade(i,T,-dt[i]);
	}
	for(int i=1;i<=tote;++i)++lr[e[i].id+1];
	for(int i=1;i<mxv;++i)lr[i+1]+=lr[i];
	for(int i=1;i<=tote;++i)e[i].id=++lr[e[i].id];
	for(int i=1;i<=tote;++i)e[i].pr=e[e[i].pr].id;
	for(int i=1;i<=tote;++i)while(e[i].id!=i)swap(e[i],e[e[i].id]);
}
int dis[maxn_v+5],q[maxn_v+5],hd,tl;
bool bfs(){
	for(int i=1;i<=mxv;++i)dis[i]=-1;
	hd=1,tl=1,q[1]=S,dis[S]=1;
	while(hd<=tl){
		int h=q[hd++];
		for(int i=lr[h-1]+1;i<=lr[h];++i)if(e[i].lm&&!~dis[e[i].to])dis[e[i].to]=dis[h]+1,q[++tl]=e[i].to;
	}
	return ~dis[T];
}
int dfs(int x,int y){
	if(x==T)return y;
	int sum=0;
	for(int i=lr[x-1]+1;i<=lr[x];++i){
		if(!e[i].lm||dis[e[i].to]!=dis[x]+1)continue;
		int tmp=dfs(e[i].to,min(y,e[i].lm));
		sum+=tmp,y-=tmp,e[i].lm-=tmp,e[e[i].pr].lm+=tmp;
		if(y==0)break;
	}
	if(!sum)dis[x]=-1;
	return sum;
}
int n,m,a[105],l[205],r[205],s[205],t[205];
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>m;
	for(int i=1;i<=m;++i)cin>>a[i];
	cin>>n;
	for(int i=1;i<=n;++i){
		cin>>l[i]>>r[i]>>s[i]>>t[i];
		if(t[i]==0)t[i]=m+1;
	}
	ade(m+3,1,inf),ade(1,m+4,inf);
	for(int i=1;i<=m;++i){
		if(a[i]>0)dt[m+3]-=a[i],dt[i+1]+=a[i];
		if(a[i]<0)dt[i+1]+=a[i],dt[m+4]-=a[i];
	}
	ade(m+3,m+2,inf),ade(m+2,m+4,inf);
	for(int i=1;i<=n;++i){
		ade(s[i]+1,m+4+i,r[i]-l[i]),dt[s[i]+1]-=l[i],dt[m+4+i]+=l[i];
		ade(m+4+i,m+4+i+n,inf);
		ade(m+4+i+n,t[i]+1,r[i]-l[i]),dt[m+4+i+n]-=l[i],dt[t[i]+1]+=l[i];
	}
	ade(m+4,m+3,inf);
	S=m+5+n+n,T=mxv=m+6+n+n;
	initg();
	while(bfs())ans-=dfs(S,inf);
	if(ans)cout<<"-1\n";
	else{
		for(int i=1;i<=tote;++i)ee[i]=e[i];
		for(int i=1;i<=n;++i){
			for(int j=1;j<=tote;++j)e[j]=ee[j];
			ans=0;
			S=m+4+i,T=m+4+i+n;
			while(bfs())ans-=dfs(S,inf);
			cout<<ans+inf<<".00 ";
			S=m+4+n+i,T=m+4+i;
			while(bfs())ans+=dfs(S,inf);
			cout<<ans<<".00\n";
		}
	}
	return 0;
}
```
:::

最后，你问我怎么知道是上下界网络流的？

死磕一个小时毫无收获，看一眼题解，看到上下界网络流六个字，零秒口胡出做法。
