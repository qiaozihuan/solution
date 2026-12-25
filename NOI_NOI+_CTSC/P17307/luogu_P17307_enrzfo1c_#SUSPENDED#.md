咋是直接硬做的啊。还以为是什么数据结构优化的 /lh

考虑把过程变成维护一个变量 $step$，开始为 $0$。每次经过一条边到达一个新点：

- 如果这个点是白点，那么可以将 $step$ 重置为 $0$。
- 否则，如果 $step=k$，那么就将答案加一。

显然这个东西 DP 做不了。直接贪心：维护 $f_u$ 表示 $u$ 子树内距离 $u$ 最近的白点的距离。每次到达 $u$，如果可以经过 $f_u$ 来到达它，那么我们就可以选择在那里重置一次再返回来，于是 $step\leftarrow \min(step,f_u)$。

由于 $f_u$ 是最小的那个，于是这样一定最优。

统计答案是简单的，时间复杂度 $O(n)$。

:::success[AC code]
```cpp
#define go(u) for(int i=hd[u];i;i=G[i].nxt)
const int N=5e5+8;
int n,k;
string s;
struct edge {
	int v,nxt;
}G[N<<1];
int tot,hd[N];
void add_edge(int u,int v) {
	G[++tot].v=v;
	G[tot].nxt=hd[u];
	hd[u]=tot;
}
int f[N];
void dfs(int u,int fa) {
	if(s[u]=='1') f[u]=0;
	else f[u]=INF;
	go(u) {
		int v=G[i].v;
		if(v==fa) continue;
		dfs(v,u);
		f[u]=min(f[u],f[v]+1);
	}
}
int ans[N];
void getans(int u,int fa,int step,int cnt) {
	ans[u]=cnt+(s[u]=='0');
	if(k-step>=f[u]) step=min(step,f[u]);
	if(step==k) cnt++,step=0;
	go(u) {
		int v=G[i].v;
		if(v==fa) continue;
		getans(v,u,step+1,cnt);
	}
}
void init() {
	tot=0;
	rep(i,1,n) {
		hd[i]=0;
	}
}
void solve() {
	init();
	read(n);read(k);
	read(s);s=" "+s;
	rep(i,1,n-1) {
		int u,v;
		read(u);read(v);
		add_edge(u,v);
		add_edge(v,u);
	} 
	dfs(1,0);
	getans(1,0,0,0);
	rep(i,2,n) print(ans[i]),print(' ');
	print('\n');
}
signed main()
{
	int T;read(T);
	while(T--) solve();
	return 0;
}
```
:::
