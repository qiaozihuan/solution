提供一个第一篇题解中提到的时空 $O(n | \Sigma| )$ 长剖做法。

记 $f_{u,i}$ 为在 $u$ 的子树内以字符 $i$  结尾的最长不降子序列的长度（不考虑题目中的忽略操作）。树形 dp 转移是简单的。

那么节点 $i$ 的答案可以从其子树内距离它 $P_i$ 的点的 dp 值得到，记 $g_i$ 为这些 dp 值第 $i$ 位取最大值的结果，则有

$$ans_i =  \max(g_i+[i \ge c_i])$$

（因为一个节点的 dp 值包含其儿子的 dp 值，所以不用考虑距离大于 $P_i$ 的点）。

求这类子树内距离的问题正是长剖要干的事情，这里不再赘述，不会可以看看 [CF1009F](https://www.luogu.com.cn/problem/CF1009F)。

贴出核心代码，代码中对 $f[u]$ 做了后缀 max。


```cpp
struct node{
	int f[26];
	inline void Cmax(node &y){for(int i=0;i<26;++i) f[i]=max(f[i],y.f[i]);}
}*t[N],buf[N],*now=buf,f[N];
int len[N],son[N],ans[N];
void dfs1(int p,int fa){
	len[p]=1;
	for(int o=head[p],v;o;o=nxt[o]){
		if((v=to[o])==fa) continue;
		dfs1(v,p);
		if(len[v]>=len[p]) len[p]=len[v]+1,son[p]=v;
		f[p].Cmax(f[v]);
	}
	++f[p].f[c[p]];
	for(int i=c[p]-1;~i;--i) f[p].f[i]=max(f[p].f[i],f[p].f[c[p]]);
}
inline void calc(int p){
	if(len[p]>a[p]) ans[p]=max(t[p][a[p]].f[0],t[p][a[p]].f[c[p]]+1);
	else ans[p]=1;
}
void dfs2(int p,int fa){
	t[p][0]=f[p];
	if(!son[p]) return calc(p),void();
	t[son[p]]=t[p]+1;
	dfs2(son[p],p); 
	for(int o=head[p],v;o;o=nxt[o])
		if((v=to[o])!=fa&&v!=son[p]){
			t[v]=now,now+=len[v];
			dfs2(v,p);
			for(int i=0;i<len[v];++i) t[p][i+1].Cmax(t[v][i]);
		}
	calc(p);
}
```
