:::epigraph[《史记·项羽本纪》]
楚人沐猴而冠。
:::


---

### 简要题意

给定 $k$ 个 $1\sim n$ 的置换 $p_1,p_2,\cdots,p_k$，对于这些置换相互复合生成的置换群 $S=<p_1,p_2,\cdots,p_k>$ ，求 $\dfrac{\sum\limits_{q\in S}\sigma(q)}{|S|}$ 关于一个大质数的模数。

---

### 若干关键观察

- 由于一些关于置换群的基础知识，我们知道任意一个置换 $p$ 自复合有限次后一定可以得到恒等置换 $e$ 和自身的逆置换 $p^{-1}$。

- 直接算分子分母是困难的，考虑对每一对满足 $1\le i<j\le n$ 的 $i,j$ 算 $q_i>q_j$ 的概率再累加。

- 对于一对 $i,j$，记 $A_{i,j}=\{(q_i,q_j)|q\in S\}$，那么任意 $A$ 中元素在最终结果里出现的概率是均等的。

  考虑简单证明一下：

  对于每一对 $(i,j)$ 向 $(p_{x,i},p_{x,j})(x=\overline{1,2,\dots,k})$ 连一条边权为 $p_x$ 的单向边，同时我们也可以连一条 $(p_{x,i},p_{x,j})$ 向 $(i,j)$ 边权为 $p_x^{-1}$ 的边。

  考虑对于每一个连通块指定一个根 $(a,b)$，我们找出一棵以 $(a,b)$ 为根的 dfs 树，对于连通块中任意一个点 $(x,y)$，将 $(a,b)$ 到 $(x,y)$ 的树上路径上的置换依次复合得到一个可以将 $(a,b)$ 置换到 $x,y$ 的置换 $l_{x,y}$，同理得到 $l_{x,y}^{-1}$。那么对于任意两对 $(x,y),(u,v)$，若存在一个 $q\in S,q\circ(a,b)=(x,y)$ 那么也将存在 $q'=l_{u,v}\circ l_{x,y}^{-1}\circ q$ 满足 $q'\circ(a,b)=(x,y)$。

  然后易得对任意 $(x,y),(u,v)$，$S$ 中将 $(a,b)$ 置换到 $(x,y)$ 的置换与将 $(a,b)$ 置换到 $(u,v)$ 的置换是一一对应的。

  即每一个连通块中所有元素最终是等概率出现的。

  事实上，不仅限于二元组，上述证明对任意元组均成立。

- 然后我们有了一个 $O(n^2k)$ 的做法：用 $p_1,p_2\cdots,p_k$ 依次更新 $n^2$ 个点的连通块关系。最终若一个集合中有 $A$ 个 $i<j$ 的 $(i,j)$ 和 $B$ 个 $i>j$ 的 $(i,j)$，则产生 $\dfrac{AB}{A+B}$ 的贡献。

---

### 优化？

- 就只能止步于此了吗？

- 可以看看此题[加强版的题解](https://www.luogu.com.cn/article/bk05v867)。

---

:::success[Code（简易版，略去缺省源）]
```cpp
#include<bits/stdc++.h>
using namespace std;
using FastIO::read,FastIO::print,FastIO::flush;
#define ll long long
const int mod=1e9+7;
struct Mod{
	ll v,p;
	constexpr Mod(int x){
		p=x;
		v=((__int128)(1)<<64)/p;
	}
	inline int operator()(ll x)const{
		return x-((__int128)(x)*v>>64)*p;
	}
};
const Mod bar(mod);
int n,k,ans,tot,id[3005][3005];
vector<int>p[3005];
int fa[9000005],w[9000005],siz[9000005],inv[9000005];
int find(int x){
	if(fa[x]==x)return x;
	else return fa[x]=find(fa[x]);
}
void uni(int x,int y){
	x=find(x);y=find(y);
	if(x==y)return;
	if(w[x]>w[y])swap(x,y);
	fa[x]=y;
	w[y]+=w[x];
	siz[y]+=siz[x];
}
signed main()
{
	read(k,n);
	for(int i=1;i<=k;i++){
		p[i].resize(n+1);
		for(int j=1;j<=n;j++)read(p[i][j]);
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			id[i][j]=++tot;
			fa[tot]=tot;
			siz[tot]=1;
			w[tot]=(i>j);
		}
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=n;j++){
			for(int o=1;o<=k;o++){
				int u=id[i][j],v=id[p[o][i]][p[o][j]];
				uni(u,v);
			}
		}
	}
	inv[1]=1;
	for(int i=2;i<=n*n;i++)inv[i]=bar((ll)(mod-mod/i)*inv[mod%i]);
	for(int i=1;i<=n;i++){
		for(int j=i+1;j<=n;j++){
			int p=find(id[i][j]);
			ans+=bar((ll)w[p]*inv[siz[p]]);
			ans=ans>=mod?ans-mod:ans;
		}
	}
	print(ans,'\n');
	flush();
    return 0;
}
```
:::
