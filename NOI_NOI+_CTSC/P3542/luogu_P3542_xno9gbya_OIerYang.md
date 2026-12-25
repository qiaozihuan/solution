题目已经说的非常简单了。
[Link](https://www.luogu.com.cn/problem/P3542) 

一些前置：可以首先发现由于一个点 $u$ 的子树的权值都是要比 $z_u$ 小的，即都 $z_v \in [1,z_u-1]$，这一点显而易见。

然后我们发现有一个很重要的性质：「每个权值已知的点的父亲权值也一定已知」，这说明上面肯定会形成许多的连通块，就相当于多个确定的节点下面串上一棵子树。
由于子树中的节点都是未知的，这时只需要满足子树中的节点权值小于该子树的根的权值即可。

这个时候我们考虑两种情况：
![](https://cdn.luogu.com.cn/upload/image_hosting/rjr42uzk.webp)

对于左边平级的情况，我们发现我们只能知道这些节点的数的集合而不能知道它们的值，而右边由于有大小关系可以确定他们的值。

为了区分这两种情况，我们考虑对每个点记录它的最大可能的权值 $mx_u$，然后我们就可以从大到小排序，在考虑 $x$ 时，加入 $mx_u=x$ 的 $u$，如果当前候选点只有一个，那么说明我们可以确定这个点，就将这个点弹出。否则将无法确定，只将节点弹出而不计数。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
const int N=1e6+10;
int n,rt,p[N],z[N],mx[N],ans[N],pre[N];
int nxt[N],to[N],h[N],edge_cnt;
void add(int u,int v){
	to[++edge_cnt]=v; nxt[edge_cnt]=h[u]; h[u]=edge_cnt;
}
bool used[N];
void dfs(int u,int fa_mx){
	if(z[u]>0) mx[u]=z[u],ans[u]=z[u];
	else mx[u]=pre[fa_mx];
	for(int i=h[u];i;i=nxt[i]){
		int v=to[i];
		dfs(v,mx[u]);
	}
}
int nxt_v[N],to_v[N],h_v[N],mx_cnt;
void add_v(int u,int v){
	to_v[++mx_cnt]=v; nxt_v[mx_cnt]=h_v[u]; h_v[u]=mx_cnt;
}
int main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++){
		scanf("%d%d",&p[i],&z[i]);
		if(p[i]==i) rt=i;
		else add(p[i],i);
		if(z[i]) used[z[i]]=1;
	}
	int lst=0;
	for(int i=1;i<=n+1;i++){
		pre[i]=lst;
		if(i<=n && !used[i]) lst=i;
	} 
	dfs(rt,n+1);
	for(int i=1;i<=n;i++)
		if(z[i]==0 && mx[i]>0) add_v(mx[i],i);
	int cnt=0,can_u=0;
	for(int x=n;x;x--){
		for(int i=h_v[x];i;i=nxt_v[i]){
			int u=to_v[i];
			cnt++; can_u=u;
		}
		if(!used[x]){
			if(cnt==1 && can_u>0) ans[can_u]=x,cnt=can_u=0;
			else if(cnt>0) cnt--,can_u=0;
		}
	}
	for(int i=1;i<=n;i++) printf("%d\n",ans[i]);
	return 0;
}
```
:::
