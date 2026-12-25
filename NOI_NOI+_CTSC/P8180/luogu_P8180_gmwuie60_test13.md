考虑题目本身不好计数，思考寻找某些性质或结论来做

比较容易发现对于匹配好的 $l_i$ 和 $r_i$，合法的数列是唯一的，也就是说能唯一对应一棵笛卡尔树，打个表发现是对的，因为是排列，所以如果交换某些 $(p_i,p_j)$ 后相对顺序必然发生改变，笛卡尔树的形态也会变化

现在问题就是求合法匹配的方案数，考虑将 $l_i+1$，$r_i-1$，变成一个数作为最小值的区间，能够发现，是 $n$ 个 $l_i$ 和 $r_i$ 匹配的方案数，画个图，转化成有 $2n$ 个点，$n$ 个点作为左端点，$n$ 个点作为右端点，发现对于任意匹配了合法的 $n$ 个区间后，他们线段的长度总和肯定不会变，证明考虑差分，无论怎么匹配都是对于所有的点，操作 $d_{l_i}+1$ 或 $d_{r_i}-1$，最后还原的数组形态一致

假设现在差分后的 $d$ 已经成原数组了，考虑 $d_i$ 是什么，$d_i$ 实际上就是被多少个点囊括在支配区间里，在笛卡尔树上就是深度

显然 $d_x=1$ 的 $x$ 是最小值，那么 $[1,x)$ 的最小值的 $d_y=2$，$(x,n]$ 同理

归纳一下，就是对于一个区间 $[l,r]$，设区间 $[l,r]$ 的最小值**位置**是 $x$，设 $d_x=t$ 那么 $[l,x)$ 的最小值的 $d$ 就是 $t+1$，$(x,r]$ 的最小值的 $d$ 也是 $t+1$，显然左半边的最小值和右半边的最小值是 $x$ 的儿子，所以我能够很轻松的通过 $d_i$ 还原出笛卡尔树，具体单调栈就好了

答案就容易算了，设当前点 $x$，左子树大小为 $siz_l$，右子树大小为 $siz_r$，贡献是 $\binom{siz_l+siz_r}{siz_l}$，都乘起来就好了

```c++
int n,l[MAXN],r[MAXN],d[MAXN],st[MAXN],top,siz[MAXN],root,ls[MAXN],rs[MAXN];
int fac[MAXN],fiv[MAXN],ans=1;
std::vector<int>nbr[MAXN];
int C(int x,int y){return fac[x]*fiv[y]%mod*fiv[x-y]%mod;}
vd init(){
	fac[0]=fiv[0]=1;
	for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%mod;
	fiv[n]=pow(fac[n],mod-2);
	for(int i=n-1;i>=1;i--)fiv[i]=fiv[i+1]*(i+1)%mod;
}
vd link(int u,int v){nbr[u].emplace_back(v);}
vd dfs(int u){
	if(ls[u])dfs(ls[u]);
	if(rs[u])dfs(rs[u]);
	siz[u]+=(siz[ls[u]]+siz[rs[u]]);
}
vd calc(int u){
	if(ls[u])calc(ls[u]);
	if(rs[u])calc(rs[u]);
	ans=ans*C(siz[ls[u]]+siz[rs[u]],siz[ls[u]])%mod;
}
signed main(){
	n=gi();init();
	for(int i=1;i<=n;i++)l[i]=gi(),++d[l[i]+1],siz[i]=1;
	for(int i=1;i<=n;i++)r[i]=gi(),--d[r[i]];
	for(int i=1;i<=n;i++)d[i]+=d[i-1];
	for(int i=1;i<=n;i++){
		while(top&&d[st[top]]>d[i])ls[i]=st[top--];
		if(top)rs[st[top]]=i;
		st[++top]=i;
	}
	root=st[1];
	dfs(root),calc(root);
	printf("%lld\n",ans);
	return 0;
}

```
