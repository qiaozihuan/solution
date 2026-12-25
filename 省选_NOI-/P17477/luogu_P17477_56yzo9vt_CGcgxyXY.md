# [P17477 [ICPC 2018 Jiaozuo R] Connected Subgraphs](https://www.luogu.com.cn/problem/P17477)
场切了，但是吃了十发罚时，有点幽默。
## Description
给定一个 $n$ 个点 $m$ 条边的简单无向图。  
你需要选出 $4$ 条不同的边，使得这四条边组成一个连通块，求出方案数对 $10^9+7$ 取模的结果。
## Solution
### 前置知识：
无向图三元环 & 四元环计数。  
推荐一个[学习笔记](https://www.luogu.com.cn/article/ckjwwy2o)。

四条边组成的连通块有五种形态：  
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/h95vszcn.webp)

考虑分别对这五种形态的连通块计数。  
图中的 $u$ 是计数枚举的关键点。

### 预处理
#### 0：
建图，处理出每一个点的度数 $deg_u$。
#### 1：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/tdcubi9q.webp)  
对于每一个点 $u$，求出包含 $u$ 的三元环数量 $cnt_u$。  
做一个三元环计数，顺便统计 $cnt_u$ 即可。  
复杂度 $O(m \sqrt m)$。
#### 2：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/f3t2olkx.webp)  
对于每一个点 $u$，求出以 $u$ 为一端的包含三个点的链的数量 $ct_u$。  
枚举每一个邻居 $v$，$v$ 的任意一个非 $u$ 的邻居都可以选，贡献 $deg_v-1$。  

所以 $ct_u=\sum_{\exist e(u,v)}deg_v-1$。  

复杂度 $O(n+m)$。
#### 3：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/z8tt1pxu.webp)  
对于每一个点 $u$，求出以 $u$ 为一端的包含四个点的链的数量 $lk4_u$。  
枚举每一个邻居 $v$，可以接上任意一个以 $v$ 为起点的包含三个点的链作为新的链，也就是答案加上 $ct_v$。  

但是有可能 $x=u$ 或者 $y=u$，需要减去不合法的情况。  
$x=u$ 时，$y$ 的选择为 $u$ 的任意一个非 $v$ 邻居，有 $deg_u-1$ 种。  
$y=u$ 时，$u-x-v$ 组成了一个三元环，所以每个包含 $u$ 的三元环有 $2$ 的贡献，总共为 $2cnt_u$。

所以 $lk4_u=-2cnt_u+\sum_{\exist e(u,v)}(ct_v-deg_u+1)$。  

复杂度 $O(n+m)$。
### 计数
#### 0：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/l3s81zap.webp)

枚举 $u$，$u-x-y$ 是一个三元环，$z$ 是任意一个与 $u$ 相邻且不为 $x,y$ 的点。  
所以 $u$ 的贡献是 $[deg_u \geq 3]cnt_u(deg_u-2)$。

复杂度 $O(n)$。
#### 1：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/r9gkklfc.webp)  

直接做四元环计数，是板子，可以自己搜文章。  

复杂度 $O(m \sqrt m)$。
#### 2：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/zayupds9.webp)  

选定 $u$ 之后，还要再选 $4$ 个邻居。  
所以 $u$ 的贡献是 $[deg_u \geq 4]\large\binom{deg_u}{4}$。

复杂度 $O(n)$。
#### 3：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/0h7reapj.webp)  

同样枚举 $u$，$u-v-w$ 是一个三个点的链，对应 $ct_u$，$x,y$ 为 $u$ 的两个邻居，并且五个点互不相等。  

选择了 $v-w$ 之后，$x,y$ 可以在和 $v$ 不相等的邻居里选择，总共有 $\large\binom{deg_u-1}{2}$ 种选择。  

但是还漏了 $x=w \lor y=w$ 的情况，可以发现这时候 $u-v-w(x)-u$（或 $u-v-w(y)-u$） 组成一个三元环，每个三元环会带来 $2(deg_u-2)$ 的额外贡献，所以答案需要减去 $2cnt_u(deg_u-2)$。

$u$ 的贡献就是 $[deg_u \geq 3]ct_u\binom{deg_u-1}{2}-2cnt_u(deg_u-2)$。
#### 4：
![image.png](https://cdn.luogu.com.cn/upload/image_hosting/j2d7g4vd.webp)

枚举 $u$，$u-x-y-z$ 组成一条有四个点的链，$v$ 为 $u$ 的一个邻居，并且五个点互不相等。

选择 $u-x-y-z$ 的方案对应了 $lk4_u$，$v$ 可以钦定是一个与 $x$ 不相等的邻居，方案数 $[deg_u \geq 2]lk4_u(deg_u-1)$。

考虑 $v=y$ 和 $v=z$ 的情况。  
$v=y$ 时，这五个点构成了形态 $0$，每个形态 $0$ 会带来 $2$ 的额外贡献，最后把多出来的减去就行。  
$v=z$ 时，这五个点构成了四元环，每个四元环带来了 $8$ 的额外贡献，最后也减掉就行。

发现最终每一个五个点的链在两个方向上会分别被统计一次，所以最终答案要除以 $2$。

### 计算答案 & 复杂度
最后把五个形态的答案加起来就行。  

总时间复杂度 $O(m \sqrt m)$，空间复杂度 $O(n+m)$。

时间瓶颈在三元环计数和四元环计数。
## Code
代码里面的变量和题解不一样，是因为场上想到啥就先统计啥了，题解把复杂的两个放到了后面。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=b;a<=c;++a)
const int N=1e5+5,P=1e9+7,I24=41666667,I2=(P+1)/2;
int T;
int n,m;
vector <int> g[N],ng[N],rg[N];
int deg[N];
int vis[N],buc[N];
ll cnt[N],ct[N],lk4[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n>>m;
		rep(u,1,n) g[u].clear(),ng[u].clear(),rg[u].clear();
		rep(u,1,n) deg[u]=0;
		rep(u,1,n) vis[u]=buc[u]=0;
		rep(u,1,n) cnt[u]=ct[u]=lk4[u]=0;
		while(m--){
			int u,v;
			cin>>u>>v;
			g[u].push_back(v);
			g[v].push_back(u);
			++deg[u],++deg[v];
		}
		ll a0=0,a1=0,a2=0,a3=0,a4=0;
		rep(u,1,n) for(int v:g[u]) if(deg[u]<deg[v]||deg[u]==deg[v]&&u<v) rg[v].push_back(u),ng[u].push_back(v);
		rep(u,1,n){
			for(int v:rg[u]) for(int w:g[v]) if(deg[u]>deg[w]||deg[u]==deg[w]&&u>w) a0+=buc[w]++;
			a0%=P;
			for(int v:rg[u]) for(int w:g[v]) buc[w]=0;
		}
		rep(u,1,n){
			for(int v:ng[u]) vis[v]=1;
			for(int v:ng[u]) for(int w:ng[v]) if(vis[w]) ++cnt[u],++cnt[v],++cnt[w];
			for(int v:ng[u]) vis[v]=0;
		}
		rep(u,1,n){
			cnt[u]=(cnt[u]%P+P)%P;
			for(int v:g[u]) ct[u]+=deg[v]-1;
			ct[u]=(ct[u]%P+P)%P;
		}
		rep(u,1,n){
			for(int v:g[u]) lk4[u]+=ct[v]-deg[u]+1;
			lk4[u]-=cnt[u]*2;
			lk4[u]=(lk4[u]%P+P)%P;
		}
		rep(u,1,n){
			if(deg[u]>=3) a1+=1LL*cnt[u]*(deg[u]-2)%P;
			if(deg[u]>=3) a2+=1LL*ct[u]*(deg[u]-1)%P*(deg[u]-2)%P*I2%P-cnt[u]*(deg[u]-2)*2%P;
			if(deg[u]>=4) a3+=1LL*deg[u]*(deg[u]-1)%P*(deg[u]-2)%P*(deg[u]-3)%P*I24%P;
			if(deg[u]>=2) a4+=1LL*lk4[u]*(deg[u]-1)%P;
			a1=(a1%P+P)%P;
			a2=(a2%P+P)%P;
			a3=(a3%P+P)%P;
			a4=(a4%P+P)%P;
		}
		a4-=a1*2+a0*8;
		a4=(a4%P+P)%P;
		a4=a4*I2%P;
		cout<<(a0+a1+a2+a3+a4)%P<<'\n';
	}
	return 0;
}
```
