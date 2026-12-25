### 分析

观察样例#1：
```
2
1 2
3
4
```
- 路径节点数为 $1$ 时，最小值为 $3$。

- 路径节点数为 $2$ 时，最小值为 $\dfrac {3 \times4} {2}=6$。

我们发现：节点数增加了，但值却增大了。这是因为，$\dfrac {4} {2} \ge 1$，导致多加的 $4$ 不如不加。

同理，假设原始路径魔力值之积为 $p$ 且包括 $q$ 个点，当我们只考虑加入一个数 $x$ 且使得新路径更优时，有：
$$\dfrac{p}{q}> \dfrac{p\cdot x}{q+1}$$
推得：
$$ (x-1)q<1$$
只有 $x=1$ 时满足。

至此我们可以得出，当路径上绝大部分为 $1$ 才可能成为最优解，因为加入非 $1$ 点一定不优。

易知，**全为 $1$ 的路径**可能成为最优解。

那么，什么样的**包含非 $1$ 点的路径**可能成为最优解呢？

首先，不存在 $1$ 的情况最小值即**最小的点权**。

然后考虑合并路径。

设路径 $1$ 魔力值之积为 $p_1$ 且包括 $q_1$ 个点，路径 $2$ 魔力值之积为 $p_2$ 且包括 $q_2$ 个点，合并处的点 $x$ 不被包含于上述路径。

令 $\dfrac{p_1}{q_1}\le\dfrac{p_2}{q_2}$

合并后的路径更优时：
$$\dfrac{p_1}{q_1}>\dfrac{p_1\cdot p_2\cdot x}{q_1+q_2+1}$$
~~程序暴力代值~~可得 $x\le 2$，且 $x=2$ 时 $p_1=p_2=1,q_1=q_2$。

**即有一个 $2$ 且其两端都是全 $1$ 链的路径**也可能成为最优解。另外，两端的全 $1$ 链长度必须为最长全 $1$ 路径的长度。

全 $1$ 路径可以参考求树直径动态规划做法，关键在于如何求含 $2$ 路径。

手动构造样例，可以发现 $2$ 一定出现在一条全 $1$ 链的父亲处，另一条可能在 $2$ 的另一儿子或父亲处出现。~~我们就可以暴力地寻找链~~。

### 代码

提示：本篇非稳定做法，复杂度未知，可能 TLE，欢迎优化~~并薄纱我~~。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 1000005
namespace IN{
	int res;
	char ch;
	inline int read(){
		res=0;
		ch=getchar();
		while(!isdigit(ch))ch=getchar();
		while(isdigit(ch))res=res*10+(ch-'0'),ch=getchar();
		return res;
	}
}
using IN::read;
mt19937 rnd(time(0));

int n;
int pt[N],fa[N];
bool vis[N];
int down[N],mxc[N],md,mc;
int ans;

struct node{
	int to,nxt;
}e[N<<1];
int head[N],cnt=0;
void add_edge(int a,int b){
	cnt++;
	e[cnt]={b,head[a]};
	head[a]=cnt;
}

void dfs(int u,int pre){
	fa[u]=pre;
	if(pt[u]==1){
		down[u]=1;
		for(int i=head[u],v=e[i].to;i;i=e[i].nxt,v=e[i].to){
			if(v==pre)continue;	
			dfs(v,u);
			mxc[u]=max(mxc[u],down[u]+down[v]);
			down[u]=max(down[u],down[v]+1);
		}
	}else for(int i=head[u],v=e[i].to;i;i=e[i].nxt,v=e[i].to)if(v!=pre)dfs(v,u);
}
int _dfs(int u,int pre){
	if(pt[u]!=1)return 0;
	int res=0;
	for(int i=head[u],v=e[i].to;i;i=e[i].nxt,v=e[i].to)if(v!=pre)res=max(res,_dfs(v,u));
	return res+1;
}

int32_t main(){
	n=read();
	for(int i=1,x,y;i<n;i++){
		x=read(),y=read();
		add_edge(x,y),add_edge(y,x);
	}
	for(int i=1;i<=n;i++)pt[i]=read();
	dfs(rnd()%n+1,0);
	for(int i=1;i<=n;i++)md=max(md,down[i]),mc=max(mc,mxc[i]);
	if(md<mc)cout<<1<<'/'<<mc,exit(0);
	if(md==0){
		ans=INT_MAX;
		for(int i=1;i<=n;i++)ans=min(ans,pt[i]);
		cout<<ans<<"/1";
		exit(0);
	}
	for(int i=1;i<=n;i++)if(down[i]==md&&pt[fa[i]]==2&&!vis[fa[i]]){
		vis[fa[i]]=1;
		for(int j=head[fa[i]],v=e[j].to;j;j=e[j].nxt,v=e[j].to){
			if(v==i)continue;
			if(_dfs(v,fa[i])==md){
				cout<<2<<'/'<<(md*2+1);
				exit(0);
			}
		}
		if(_dfs(fa[fa[i]],fa[i])==md)cout<<2<<'/'<<(md*2+1),exit(0);
	}
	cout<<1<<'/'<<mc;
	return 0;
}

```
[可能的最优解](https://www.luogu.com.cn/record/172981611)
