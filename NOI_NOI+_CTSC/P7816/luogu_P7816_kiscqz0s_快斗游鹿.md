## 思路

先来考虑边权均为 $1$ 的特殊情况。根据权值和为奇数这个条件，每个点度数一定是奇数，则 $n$ 一定为偶数。因为每条边都会产生 $2$ 的度数，最后的度数和一定是偶数。

度数全是奇数的图没啥性质，但是度数全是偶数的图却很特殊，因为这种图中一定存在**欧拉回路**。这启发我们建立一个超级点 $s$，并将 $s$ 与图中所有点连虚边，边权为 $1$。如图所示：

![](https://cdn.luogu.com.cn/upload/image_hosting/in7xm2pp.png)

连完边之后呢？我们只需要求出一条欧拉回路，就是答案了！为什么？根据欧拉回路的性质，它可以看做是一个个环拼在一起，所以每个点的出度均等于入度，而每个点又都连了一条虚边，所以出度减入度的差的绝对值一定为 $1$。

然后再考虑边权 $1,2$ 的情况。沿用上种方法的策略，我们让 $s$ 与所有度数为奇数的点连边。但这样会有个问题，就是 $s$ 的度数是否是偶数？首先，因为权值和是奇数，所以每个点连的 $1$ 边一定是奇数条，且 $n$ 为偶数。那么当一个点度数为奇数时，就说明它连了偶数条 $2$ 边，其余点连了奇数条 $2$ 边。而**连偶数条 $2$ 边的点数一定为偶数**，怎么证明呢？

考虑分类讨论。当一条 $2$ 边加入时：

若当前两个端点度数为奇数，奇数。则加完后度数变为偶数，偶数。点数变化为 $2$。

若当前两个端点度数为偶数，偶数。则加完后度数变为奇数，奇数。点数变化为 $2$。

若当前两个端点度数为奇数，偶数。则加完后度数变为偶数，奇数。点数不变。

发现变化量都是偶数，故最后结果肯定也是偶数。解决了这个问题后，同样跑一遍欧拉回路就可以了。

例如样例的一种解法：

![](https://cdn.luogu.com.cn/upload/image_hosting/8lv3cg9o.png)

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e7+5;
struct edge{
	int to,nxt,ans,w;
}e[N<<1];
int n,m,cnt=1,head[N],d[N],nxt[N<<1],fst[N][3];
inline int read(){
	int x=0,f=0;
	char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-') f=1;
		c=getchar();
	}
	while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=getchar();
	return f?-x:x;
}
void add(int u,int v,int w){
	d[v]++;
	e[++cnt].to=v;
	e[cnt].nxt=head[u];
	e[cnt].ans=-1;
	e[cnt].w=w;
	nxt[cnt]=fst[u][w];
	head[u]=cnt;fst[u][w]=cnt;
}
void dfs(int u,int lst){
	while(fst[u][lst]&&e[fst[u][lst]].ans!=-1)fst[u][lst]=nxt[fst[u][lst]];
	if(!fst[u][lst])lst=(lst==1)?2:1;
	while(fst[u][lst]&&e[fst[u][lst]].ans!=-1)fst[u][lst]=nxt[fst[u][lst]];
	if(!fst[u][lst])return;
	int now=fst[u][lst];
	fst[u][lst]=nxt[fst[u][lst]];
	e[now].ans=0;e[now^1].ans=1;
	dfs(e[now].to,lst);
	for(int i=head[u];i;i=e[i].nxt){
		head[u]=e[i].nxt;
		if(e[i].ans==-1)e[i].ans=0,e[i^1].ans=1,dfs(e[i].to,e[i].w);
	}
}
int main(){
	freopen("data.in","r",stdin);
	freopen("data.out","w",stdout); 
	n=read();m=read();
	for(int i=1;i<=m;i++){
		int u,v,w;u=read();v=read();w=read();
		add(u,v,w);add(v,u,w);
	}
	for(int i=1;i<=n;i++){
		if(d[i]%2==1){
			add(n+1,i,1);add(i,n+1,1);
		}
	}
	dfs(1,1);
	for(int i=1;i<=m;i++)cout<<e[i*2].ans;
}
//checker.exe data.in data.out data.out

```
