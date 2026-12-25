考虑固定根的一棵 dfs 生成树。注意到，如果我们选择一条根链，并且剩余子树均满足完全属于 $A$ 或 $B$，则构造合法。

这是显然的，因为返祖边要么连到当前子树内，要么连到链上。

不妨维护变量 $x$，选择子树到 $A$ 则 $x\gets x+siz_u$，否则 $x\gets x-siz_u$。最终即要求 $x=0$。

我们断言，如果根链每一次选当前儿子中 $siz$ 最大的，剩余贪心使得 $x$ 绝对值尽量小，则在 $|x|\le siz_u$ 取到任意 $x$ 均能够构造。

可以归纳证明，最终剩余单点显然 $x$ 可以取到 $0,1,-1$ 中任意。只需证明每一次 $|x|\le siz_u$ 贪心选择后 $|x|\le siz_v$，$v$ 为重儿子。

这也可以归纳证明，过程是简单的。

于是做完了，复杂度 $O(n)$。

:::info[code]
```cpp
void dfs3(int u,int x){
	if(x+siz[u]==0)return A.push_back(u);
	else if(x-siz[u]==0)return B.push_back(u);
	lst=u;
	if(siz[u]==1&&x==0)return ;
	for(int i=1;i<E[u].size();i++)if(siz[E[u][i]]>siz[E[u][0]])swap(E[u][i],E[u][0]);
	for(int i=1;i<E[u].size();i++){
		int v=E[u][i];
		if(abs(x-siz[v])>abs(x+siz[v]))A.push_back(v),x+=siz[v];
		else B.push_back(v),x-=siz[v];
	}
	dfs3(E[u][0],x);
}
```
:::
