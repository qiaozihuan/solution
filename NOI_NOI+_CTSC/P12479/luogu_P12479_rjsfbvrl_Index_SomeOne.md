居然没有场切，我已经菜完了。
## 思路
设 $s_i=w_i-X$ ，且 $f_i=s_i+\sum_{u\in Son}\max(f_u,0)$ ，我们可以知道当一个 $X$ 使得 $f_i=0$ 时，$X$ 就是点 $i$ 的答案。我们考虑使 $X$ 逐渐减小，显然 $f$ 会逐渐增大。当一个 $X$ 使得 $f_v$ 恰好等于 $0$ ，那么在接下来 $X$ 继续减小时，$v$ 的父亲一定会选则加上 $f_v$，所以我们考虑用并查集维护连通块，用优先队列从大往小更新每一个节点的答案并且合并连通块。时间复杂度 $O(n\log n)$。
## AC 代码
```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000000
using namespace std;
struct Que{
	int id;
	double v;
	bool friend operator<(Que x,Que y){return y.v>x.v;}
};
int n,fa[N+5],f[N+5],s[N+5],w[N+5],sum[N+5]={};
double ans[N+5];
priority_queue<Que>q;
int find(int x){
	if(f[x]==x)return x;
	int root=find(f[x]);
	return f[x]=root;
}
void merge(int x,int y){f[x]=y,s[y]+=s[x],sum[y]+=sum[x];return;}
int read(){
	int f=1,g=0;
	char ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while('0'<=ch&&ch<='9'){
		g=g*10+ch-'0';
		ch=getchar();
	}
	return f*g;
}
main(){
	n=read();
	for(int i=2;i<=n;i++)fa[i]=read();
	for(int i=1;i<=n;i++)w[i]=read(),f[i]=i,s[i]=1,sum[i]=w[i],q.push({i,1.0*w[i]});
	while(q.size()){
		while(q.size()&&ans[q.top().id])q.pop();
		if(q.empty())break;
		ans[q.top().id]=q.top().v;
		if(fa[q.top().id])merge(find(q.top().id),find(fa[q.top().id]));
		q.push({find(q.top().id),sum[find(q.top().id)]*1.0/s[find(q.top().id)]});
	}
	for(int i=1;i<=n;i++)printf("%.10lf\n",ans[i]);
	return 0;
}
```
