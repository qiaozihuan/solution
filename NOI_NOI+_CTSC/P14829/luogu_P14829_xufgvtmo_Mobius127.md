默认 $n, q$ 同阶。

注意到询问区间可拆分，即 $f(l, r, u)=\max(f(l, mid, u), f(mid+1, r, u))$，故考虑利用线段树拆成 $O(\log n)$ 个询问。

对于线段树的一个节点 $a_{[l, r]}$ 和挂在这个节点上的询问 $q_{1}, q_2, \dots q_m$，对这些点建立虚树，遍历虚树时，通过判断兄弟子树中是否存在 $a$ 中的点，可以很轻松维护虚树上每一个点 $x$ 的 $f(l, r, x)$。

```cpp
void dit(int x, int r){
	if(col[x]) r=max(r, x);
	res[x]=max(r, (siz[x]?x:0));
	for(int i=head[x], v; i; i=e[i].nxt){
		v=e[i].to;int nxt=r;
		if(siz[x]-siz[v]>0) nxt=max(nxt, x);
		dit(v, nxt);
	}
	head[x]=0;
	siz[x]=col[x]=0;
}
```

$col_x$ 表示 $x\in a_{[l, r]}$，$siz_x=\sum_{y\sube T_{x}} col_y$，$res_x$ 即这次虚树计算的 $f(l, r, x)$。

建虚树需要先对点按 $dfn$ 排序，通过离线询问预先排序 $q$，归并处理 $a$ 的排序，建立虚树时再进行一次归并可以做到 $O(n\log n)$
