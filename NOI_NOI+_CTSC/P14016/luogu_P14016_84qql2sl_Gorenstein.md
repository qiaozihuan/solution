先来看一棵树的任何子树中合法的拓扑序数量。设 $g_x$ 为这个数量，首先有

$$
g_x=\frac{(sz_x-1)!}{\prod_{y\in\operatorname{son}(x)}(sz_y)!}g_y=(sz_x-1)!\prod_{y\in\operatorname{son}(x)}\frac{g_y}{sz_y!}.
$$

为了便于计算，下面归纳地证明

$$
g_x=\frac{sz_x!}{\prod_{y\in\operatorname{sub}(x)}sz_y}.
$$

当 $x$ 是叶子结点时命题显然成立。假设命题对 $x$ 的所有子结点成立，来看 $g_x$。根据归纳假设

$$
\begin{aligned}
g_x&=(sz_x-1)!\prod_{y\in\operatorname{son}(x)}\frac{sz_y!}{sz_y!\prod_{z\in\operatorname{sub}(y)}sz_z}\\
&=(sz_x-1)!\frac{1}{\prod_{z\in\operatorname{sub}(x),z\neq x}sz_z}\\
&=\frac{sz_x!}{\prod_{y\in\operatorname{sub}(x)}sz_y}.
\end{aligned}
$$

设 $f_{x,i}$ 表示视作将 $x$ 以下的枝叶摘掉后，结点 $x$ 在拓扑序中为第 $i$ 个位置的方案数。从 $f_{x,i}$ 转移到子结点 $f_{y,j}$ 时，$x$ 子树中除去 $y$ 的子树后那剩下 $sz_x-sz_y-1$ 个点能在 $n-i-sz_y$ 个位置中任意选，这些 $x$ 的子树相互之间又有上文所证的方案数，综之

$$
f_{y,j}=\sum_{i=1}^{j-1}f_{x,i}\binom{n-i-sz_y}{sz_x-sz_y-1}\frac{(sz_x-sz_y-1)!}{\prod_{z\in\operatorname{sub(x)}\setminus(\{x\}\cup\operatorname{sub}(y))}sz_z},
$$

而最终答案为

$$
f_{x,x}\binom{n-x}{sz_x-1}g_x=f_{x,x}\binom{n-x}{sz_x-1}\frac{sz_x!}{\prod_{y\in\operatorname{sub}(x)}sz_y}.
$$

```cpp
void dfs1(ll x,ll fa){
	s[x]=psz[x]=1;
	for(ll i=head[x];i;i=nxt[i]){
		ll y=ver[i];
		if(y==fa)continue;
		dfs1(y,x),s[x]+=s[y],psz[x]=psz[x]*psz[y]%mod;
	}
	psz[x]=psz[x]*s[x]%mod,ipsz[x]=Qpow(psz[x],mod-2);
}
void dfs2(ll x,ll fa){
	for(ll i=head[x];i;i=nxt[i]){
		ll y=ver[i];
		if(y==fa)continue;
		for(ll q=2;q<=n-s[y]+1;q++)
			f[y][q]=(f[y][q-1]+f[x][q-1]*C(n-(q-1)-s[y],s[x]-s[y]-1)%mod*jc[s[x]-s[y]-1]%mod*ipsz[x]%mod*psz[y]%mod*s[x]%mod)%mod;
		dfs2(y,x);
	}
}
```
