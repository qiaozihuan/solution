## [题目传送门](https://www.luogu.com.cn/problem/P8973)

## 附图
![](https://cdn.luogu.com.cn/upload/image_hosting/wnfvqwdc.png)

## 步骤
### 一、输入
1. 直接输入，把树存下来。

### 二、子树内部匹配（从下往上遍历）
1. 假设该子树的根节点为 $u$，设 $f_u$ 表示包含点 $u$ 的点集有几个。（此时假设 $u=2$）。
2. 设 $h_u$ 表示包含点 $u$ 的链式点集有几个。（如 $V_u=\{ 2,10 \}$ 或 $V_u=\{ 2,6 \}$）。
   - 看图可得，包含点 $u$ 的链式点集个数等于其所有子节点 $v$ 的链式点集个数加其子节点的个数，即令 $d_u$ 表示在以 $u$ 为根的子树中所有链式点集的个数。
   - 因为对于包含点 $v$ 的链式点集，直接在其中加上点 $u$ 即可。其次因为两个点就可形成一个点集，所以可以形成其子节点的个数个点集。
   - $ h_u=\sum\limits_{v \in u} d_v+size_v $ 
   - $d_u=h_u+\sum\limits_{v \in u} d_v$
   - $f_u=f_u+h_u$
3. 求从点 $u$ 分出两条链的点集个数。（如 $V_u=\{ 10,5,2,7 \}$）。
   - 可以从两个子树中选出一条链或一个点，根据乘法原理相乘即可。
   - $f_u=f_u+\frac{1}{2} \times \sum\limits_{v1,v2 \in u,v1\ne v2} (d_{v1}+size_{v1} )\times (d_{v2}+size_{v2})$
   - 化简式子 $: f_u=f_u+\frac{1}{2} \times (\sum\limits_{v \in u} d_v+size_v)^2-\frac{1}{2} \times \sum\limits_{v \in u} (d_v+size_v)^2$

### 三、子树与其父节点匹配（从上往下遍历）
1. 假设该子树的根节点为 $u$，设 $f_u$ 表示包含点 $u$ 的点集有几个。（此时假设 $u=2$，并钦定一个子节点 $v$，设 $v=5$）。
2. 设 $e_v$ 表示点 $v$ 向上形成链式点集（点 $u$ 是其中深度最浅的）。（如 $V_u=\{ 2,7 \}$）。
   - 令 $e_v$ 等于在以 $u$ 为根的子树中所有链式点集的个数减去点 $v$ 的贡献，并加上点 $u$ 的子树大小减点 $v$ 的子树大小（上文提到过，两个点也可构成一个点集）。
   - $e_v=d_u-d_v-size_v+size_u-size_v$
   - 化简式子 $: e_v=d_u-d_v \times 2-size_v \times 2+size_u$
3. 点 $v$ 向上形成链式点集中的最近公共祖先可并不一定是点 $u$，可以是点 $v$ 的任意一个祖先。（如 $V_u=\{ 5,2,7 \}$ 或 $V_u=\{ 5,1,4 \}$）。
	- 但在点 $v$ 和其祖先的路径上还有其他节点，都有两种情况，加与不加。设 $k_v$ 表示点 $v$ 向上形成链式点集的数量，在递归计算即可。
   - $k_v=k_u \times 2+e_v$
4. 向上形成链式点集求完了，往下拓展的方案为点 $v$ 的链式点集加其节点本身。
5. 根据乘法原理相乘上方答案和下方答案。
	- $f_v=f_v+k_v \times (h_v+1)$
    
### 四、输出
1. 因为 $f_i$ 表示包含点 $i$ 的点集有几个，而且要 $\bmod \ 998244353$。但最后输出的 $ans$ 不用。
	- $ans=\operatorname{xor}^{i=1} _ n \ f_i \times i$
2. 输出答案 $ans$。


## 代码
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+10;
const int mod=1e9+7;
const int two=5e8+4;
int n,x,y,fat[N],ans=0;
int f[N],h[N],d[N],e[N],k[N],size[N];
//答案 链的数量 链数量之和 非该子树答案 非该子树答案之和 子树大小 
vector<int>g[N];
void dfs_in(int u,int fa){
	fat[u]=fa;
	size[u]=1;
	int sum=0,num=0;
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==fat[u])continue;
		dfs_in(v,u);
		size[u]+=size[v];//子树大小 
		int add=d[v]+size[v];
		add%=mod;
		h[u]+=add;h[u]%=mod;//链式点集个数 
		d[u]+=d[v];d[u]%=mod;//链式点集个数和 
		num=(num+add*add%mod)%mod;
		sum=(sum+add)%mod;
	}
	sum=(sum*sum)%mod;
	int cnt=((sum-num+mod)%mod*two)%mod;
	f[u]=(f[u]+h[u]+cnt)%mod;//计算答案 
	d[u]=(d[u]+h[u])%mod;//链式点集个数和 
}
void dfs_out(int u,int fa){
	for(int i=0;i<g[u].size();i++){
		int v=g[u][i];
		if(v==fa)continue;
		int sum=(h[v]+1)%mod;
		e[v]=d[u]-d[v]*2-size[v]*2+size[u]+mod*4;//非该子树答案
		e[v]%=mod;
		k[v]=(k[u]*2%mod)+e[v];//非该子树答案之和
		k[v]%=mod;
		f[v]=(f[v]+k[v]*sum%mod)%mod;//计算答案 
		dfs_out(v,u);
	}
}
signed main(){
	cin >>n;
	for(int i=1;i<n;i++){
		cin >>x>>y;
		g[x].push_back(y);
		g[y].push_back(x);
	}
	dfs_in(1,0);
	dfs_out(1,0);
	for(int i=1;i<=n;i++){
		f[i]%=mod;
		ans=ans^(f[i]*i);
	}
	cout <<ans;
	return 0;
}
```
