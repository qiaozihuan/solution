### Solution

考虑到先后顺序进行图论建模。对于每一个 $i$，将 $a_i$ 向 $i$ 连边。于是当图出现环时无解。有解则转化为一个以 $0$ 为根的树。

设当前权值最小的节点为 $x$，那么如果 $x$ 之前的节点被染过色了，$x$ 就一定要染色。不妨将 $x$ 与之前的节点合并成一个块。

对于每一个块，我们需要判断如何调整先后顺序来使得贡献最小。先给一个贪心结论吧：根据平均数从小到大。

如何证明？

对于两个块 $A$ 和 $B$，我们设它们的大小分别为 $n$ 和 $m$。

- 若将 $A$ 排在 $B$ 前进行操作，贡献即为 $\sum\limits_{i=1}^{n} A_i \times i +\sum\limits_{i=1}^{m} B_i \times (i+n)$。

- 若将 $B$ 排在 $A$ 前进行操作，贡献即为 $\sum\limits_{i=1}^{m} B_i \times i +\sum\limits_{i=1}^{n} A_i \times (i+m)$。

相减得出：$m\sum\limits_{i=1}^{n} A_i-n\sum\limits_{i=1}^{m} B_i$。

当该值 $<0$ 时，也就是如下时，$A$ 排在 $B$ 前进行操作贡献更小。否则反之：
$$m\sum\limits_{i=1}^{n} A_i-n\sum\limits_{i=1}^{m} B_i<0$$

$$m\sum\limits_{i=1}^{n} A_i<n\sum\limits_{i=1}^{m} B_i$$

$$\frac{\sum\limits_{i=1}^{n} A_i}{n}<\frac{\sum\limits_{i=1}^{m} B_i}{m}$$

易发现，这便是 $A$ 和 $B$ 两者的平均数。

证毕。

使用并查集维护块的大小、总和，使用小根堆维护当前权值最小的节点即可。时间复杂度 $\mathcal{O}(n \log n)$。

### Code


```cpp
/* 云云珂爱！ */ 
#include<bits/stdc++.h>
#define int long long
#define endl "\n"
using namespace std;
int t,n,rt,ans=0;
struct node{
	int fa,sum,siz;
}qwq[500005];
int f[500005];
int sum=0;
bool vis[500005];
priority_queue<pair<long double,int>,vector<pair<long double,int> >,greater<pair<long double,int> > > q;
int find(int x){
	if(f[x]==x) return x;
	return f[x]=find(f[x]);
}
struct Edge{
	int to,nxt;
}w[500005];
int hd[500005],ecnt;
void Link(int x,int y){
	++ecnt;
	w[ecnt].to=y;
	w[ecnt].nxt=hd[x];
	hd[x]=ecnt;
	return ;
}
void dfs(int x){
	if(vis[x]) return ;
	vis[x]=1; sum++;
	for(int i=hd[x];i!=0;i=w[i].nxt){
		int y=w[i].to;
		dfs(y);
	}
	return ;
}
int read(){
    int x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return x*f;
}
signed main(){
	n=read(); rt=0;
	for(int i=0;i<=n;i++) f[i]=i;
	for(int i=0;i<=n;i++) qwq[i].siz=1;
	for(int i=1;i<=n;i++){
		qwq[i].fa=read(); 
		Link(qwq[i].fa,i);
	}
	dfs(0);
	if(sum<=n){
		printf("-1\n");
		return 0;
	}
	for(int i=1;i<=n;i++){
		qwq[i].sum=read();
		q.push(make_pair(qwq[i].sum,i));
	}
	memset(vis,0,sizeof(vis));
	while(!q.empty()){
		int x=q.top().second;
		q.pop();
		if(vis[x]) continue;
		vis[x]=true;
		int fa=find(qwq[x].fa);
		ans+=qwq[fa].siz*qwq[x].sum;
		qwq[fa].siz+=qwq[x].siz;
		qwq[fa].sum+=qwq[x].sum;
		f[x]=fa;
		if(fa^rt) q.push(make_pair((long double)((1.0*qwq[fa].sum)/(long double)(1.0*qwq[fa].siz)),fa));
	}
	printf("%lld\n",ans);
	return 0;
}
```
