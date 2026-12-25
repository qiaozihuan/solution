# 洛谷 P17408

## 思路
我们钦定点 $u$ 为根，发现选择与 $x$ 在不同子树内的 $y$ 会经过 $u$，否则不会经过。

因此当且仅当点 $u$ 的度数为 $1$ 时必定不会停止

同一子树内的 $x$ 答案相同。证明是显然的：对于每一个可能的 $y$，若 $x$ 与之在同一子树内，则必定转移到 $y$；否则有 $p$ 的概率停止，$1-p$ 的概率转移到 $y$。

显然，我们不关心子树的具体形态，而且相同大小的子树是对称的。所以我们考虑子树的大小。

设 $E(f_{s,u})$ 表示以 $u$ 为根，当前所在子树大小为 $s$，期望走多少步；$E(g_u)$ 表示以 $u$ 为根，从可行的随机点出发，期望走多少步。

:::info[我们先推导 $E(f_{s,u})$]{open}

$$
E(f_{s,u})=1+\frac{s}{n-1}\cdot E(f_{s,u})+(1-p)\cdot E(\text{从其他子树内的随机点出发})
$$

$y$ 在本子树内此次操作完成的概率为 $1$，拆为 $p$ 和 $1-p$ 两部分，推导得：

$$
E(f_{s,u})=1+p\cdot\frac{s}{n-1}\cdot E(f_{s,u})+(1-p)\cdot E(g_u)
$$

移项后再把系数除过去：

:::

$$
\boxed{E(f_{s,u})=\frac{1+(1-p)\cdot E(g_u)}{1-p\cdot s/(n-1)}}
$$

:::info[再来推导 $E(g_u)$]{open}

用 $size_i$ 表示 $i$ 所在子树的大小：

$$
E(g_u)=\frac{1}{n-1}\cdot\sum_{\substack{i=1\\i\ne u}}^{n}E(f_{size_i,u})
$$

相同子树的大小显然相同，将它们的贡献合并：

$$
E(g_u)=\frac{1}{n-1}\cdot\sum_{i\leftrightarrow u}size_i\cdot E(f_{size_i,u})
$$

两边同时乘 $n-1$，然后将 $E(f_{size_i,u})$ 展开：

$$
(n-1)\cdot E(g_u)=\sum_{i\leftrightarrow u}size_i\cdot \frac{1+(1-p)\cdot E(g_u)}{1-p\cdot size_i/(n-1)}
$$

发现分数线上面跟 $i$ 无关，提出来：

$$
(n-1)\cdot E(g_u)=[1+(1-p)\cdot E(g_u)]\cdot\sum_{i\leftrightarrow u}\frac{size_i}{1-p\cdot size_i/(n-1)}
$$

设 $sum=\sum_{i\leftrightarrow u}size_i/(1-p\cdot size_i/(n-1))$，则原式变为：

$$
(n-1)\cdot E(g_u)=[1+(1-p)\cdot E(g_u)]\cdot sum
$$

移项，除系数：
:::

$$
\boxed{E(g_u)=\frac{sum}{n-1-(1-p)\cdot sum}}
$$
$$
\text{其中}sum=\sum_{i\leftrightarrow u}\frac{size_i}{(1-p\cdot size_i/(n-1))}
$$

## 代码实现

时间复杂度 $O(n\log V)$，瓶颈在于求逆元。

实现中可以进行一些简化，比如把常用且与 $u$ 无关的 $1/(1-p\cdot size_i/(n-1)$ 封装成函数。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=1e5,K=20,mod=998244353;
int n,p,q,k,_,siz[N+5],dep[N+5],g[N+5],st[K+5][N+5];
//k是log2n
//siz[i]是i在以1为根时的子树大小，包含节点1的子树大小为n-siz[u]
//dep[i]是i在以1为根时的深度 
//st[i][j]是j的(1<<i)次祖先 
vector<int> e[N+5];
int fpw(int a,int b){//快速幂，a在%mod意义下的b次方 
	int ans=1;
	for(;b;){
		if(b&1){
			ans=ans*a%mod;
		}
		a=a*a%mod;
		b>>=1;
	}
	return ans;
}
int prt(int a,int b){//利用st表，寻找a的b次祖先 
	for(int i=0;i<=k;i++){
		if(b&(1<<i)){
			a=st[i][a];
		}
	}
	return a;
}
int inv(int x){//求x的逆元 
	x=(x%mod+mod)%mod;
	if(x==n-1) return _;//inv(n-1)是常用逆元，减小常数 
	return fpw(x,mod-2);
}
int f(int x){//常用式子封装 
	return inv(1-p*x%mod*inv(n-1));
}
void dfs(int x){
	siz[x]=1;
	int sum=0;
	for(int i:e[x]){
		if(i!=st[0][x]){
			
			st[0][i]=x;
			for(int j=1;j<=k;j++){
				st[j][i]=st[j-1][st[j-1][i]];
			}
			
			dep[i]=dep[x]+1;
			dfs(i);
			siz[x]+=siz[i];
			
			sum+=f(siz[i])*(siz[i])%mod;//普通子树 
		}
	}
	if(x!=1) sum+=f(n-siz[x])*(n-siz[x])%mod;//包含1的子树 
	sum%=mod;
	g[x]=sum*inv(n-1-sum*(1-p))%mod;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>p>>q;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		e[u].push_back(v);
		e[v].push_back(u);
	}
	
	_=fpw(n-1,mod-2);
	for(;(1<<k)<=n;) k++;
	k--;
	p*=inv(100);
	p=(p%mod+mod)%mod;
	dfs(1);
	
	while(q--){
		int x,u,o;//o是子树大小 
		cin>>x>>u;
		if(e[u].size()==1){//无解判断 
			cout<<"-1\n";
			continue;
		}
		if(dep[x]>=dep[u]&&prt(x,dep[x]-dep[u])==u){//在根为1时，u是否是x祖先 
			o=siz[prt(x,dep[x]-dep[u]-1)];
		}
		else{
			o=n-siz[u];
		}
		cout<<(((1-p)*g[u]%mod+1)*f(o)%mod+mod)%mod<<"\n";
	}
	return 0;
}
```
