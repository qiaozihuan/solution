模拟赛题。

感谢 [MoLing_qwq](https://www.luogu.com.cn/user/710811) 和 [LittleAcbg](https://www.luogu.com.cn/user/531709) 的讲解。

Ad-hoc 不太像人类能做的题。

---

题意大致为：给定无向连通图，找一条路径 $P$，并将图中剩余节点划分为 $A,B$，使得不存在边连接 $A,B$ 两块，且 $\lvert A\rvert=\lvert B\rvert$。

---

场上有一档部分分：保证至多有一个点度数大于 $2$，即图是菊花套链。

我们考虑给这些链分配一个编号，并以此扫过，找到一个编号 $i$，使得 $\sum_{j=1}^isz_j\geq\frac{n}{2}$ 且 $\sum_{j=1}^{i-1}sz_j\leq\frac{n}{2}$。

那么我们在第 $i$ 条链上取出一个前缀作为路径 $P$；编号小于等于 $i$ 的链去除 $P$ 作为点集 $A$；编号大于 $i$ 的链去除根节点作为点集 $B$。显然存在合法方案。

---

现在无非放到一般图。

考虑 dfs，将当前在递归栈中的点作为 $P$，出栈的点作为点集 $A$，未入栈的点作为点集 $B$。

因为不存在返祖边，所以一定不存在边连接 $A,B$。

初始时假设全放在 $B$，因为进入 $u$ 时 $\lvert B\rvert$ 每次只会减小 $1$，离开 $u$ 时 $\lvert A\rvert$ 每次只会增加 $1$，故一定存在一个时刻 $\lvert A\rvert=\lvert B\rvert$。

时间复杂度 $O(n)$。

实现难度为零。

```cpp
#define N 200010

int n,m,len,cnt;
int vst[N],a[N],b[N],p[N];
vector<int>e[N];

void print(){
	if(cnt*2+len!=n)return;
	printf("%d %d\n",len,cnt);
	for(int i=1;i<=len;++i)printf("%d ",p[i]);printf("\n");
	for(int i=1;i<=n;++i)if(a[i])printf("%d ",i);printf("\n");
	for(int i=1;i<=n;++i)if(b[i])printf("%d ",i);printf("\n");
  	exit(0);
}

void dfs(int u){
	b[u]=0;p[++len]=u;vst[u]=1;
	print();
	for(int i=0;i<e[u].size();++i){
		int v=e[u][i];
    	if(vst[v])continue;
		dfs(v);
	}
	a[u]=1;--len;++cnt;
	print();
}
```
