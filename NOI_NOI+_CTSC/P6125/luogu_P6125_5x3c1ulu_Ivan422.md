::::warning[关于一些题意]{open}

注意：这里是与 P3706 [SDOI2017] 硬币游戏相同的题解，先不考虑 $P\neq \frac{1}{m}$，且 $n$ 代表字符集，$m$ 代表长度，$k$ 代表字符串个数。

::::

这是个 PGF 的板子题吗？首先观察到与歌唱王国的区别在于是多个字符串，也就是 $n=2$。但是多个字符串貌似很难啊，因为相对关系要跑一个类似容斥的东西（事实上确实如此，大概是一个方程状物，跑高消即可）。

看看怎么整。

:::info[歌唱王国的式子们]{open}

最终停止的长度就是当字符串结尾恰好为一个 $S$。我们设 $l$ 为最终终止的长度，则设 $F(x)$ 为 $l=i$ 的概率，$G(x)$ 为 $l>i$ 的概率，有：

$$
\begin{aligned}
F(x)&=\sum_{i=0}^{\infty}P(l=i)x^i\\
G(x)&=\sum_{i=0}^{\infty}P(l>i)x^i\\
\end{aligned}
$$

那么：

$$
\begin{aligned}
[x^i]G(x)&=P(l>i)\\
&=P(l=i+1)+P(l>i+1)\\
&=[x^{i+1}]G(x)+[x^{i+1}]F(x)
\end{aligned}
$$

这是一个递推的形式。对应回生成函数就是：

$$
xG(x)+1=F(x)+G(x)
$$

其中这里的 $1$ 的意思是 $[x^0]G(0)=1$，也就是 $l>0$ 一定成立。我们稍微对这个东西转化一下：

$$
F(x)=(x-1)G(x)+1
$$

求导：

$$
F'(x)=(x-1)G'(x)+G(x)
$$

此时：

$$
F'(1)=G(1)
$$

经过一些推理（利用最终停止可能依赖于 $\text{border}$ 提前停止，列出两个式子，解一下可以的出来），最终答案是：

$$
G(1)=\sum_{[1,t]\text{ is border of } s} n^{t}
$$

:::

接下来考虑推广到多个串（设为 $k$）。首先，我们发现，多个串之间的 $\text{border}$ 关系显然是可以互相套用的，因为可能在处理一个串的时候不小心就完成了别人的任务，则我们预处理一下 $\text{border}_{i,j}$ 也就是 $A_i[1,k]=A_j[m-k+1,m]$ 的全部 $k$ 集合。

怎么利用呢？我们显然需要列出多个生成函数。设 $F_i(x)$ 为首次出现序列 $A_i$ 长度为 $j$ 的概率，即：

$$
F_i(x)=\sum_{j=0}^{\infty} P_i(l=j)x^j
$$

此时根据定义，有：

$$
\sum_{i=1}^k F_i(x)=1
$$

也就是必须有赢家。

类似的，我们设没出现（全部的串**都没出现**）的概率：

$$
G(x)=\sum_{j=0}^{\infty} P(l>j)x^j
$$

则，对于单个串，上面已经给出了式子：

$$
[x^i]G(x)
=[x^{i+1}]G(x)+[x^{i+1}]F(x)\iff xG(x)+1=F(x)+G(x)
$$

考虑推理过程，你会发现本质是 $l=j$ 与 $l>j$ 概率减法的转化，那就是都不出现等于事件都不满足，直接累加概率即可得出此题的式子：

$$
xG(x)+1=G(x)+\sum_{i=1}^k F_i(x)
$$

再类似的，我们使用 $H_i(x)$ 表示前 $j$ 个没抽到，最后连抽 $m$ 下抽到了一个字符串。直接使用概率公式，有：

$$
[x^i]H(x)=[x^i]G(x)n^{-m}
$$

然后我们需要找出另外一种表示 $H(x)$ 的方式，来建立等价关系。这里，我们可以使用**结尾式**（我自己取的名字）。由于结尾式在这里被推广成了多个字符串，我们直接使用预处理的 $\text{border}_{i,j}$。

则（这里 $l$ 是已经匹配的位数，$l=i+t$）：

$$
[x^i]H(x)=\sum_{t\text{ is border of}\ (i,j)} [x^{l}]F_j(x)n^{-(m-t)}
$$

此时类似的，我们直接建立等式关系。

$$
\begin{aligned}
[x^i]G(x)n^{-m}&=\sum_{t\text{ is border of } (i,j)} [x^{l}]F_j(x)n^{-(m-t)}\\
[x^i]G(x)&=\sum_{t\text{ is border of } (i,j)} [x^l]F_j(x)n^t\\
[x^m]G(x)&=\sum_{t\text{ is border of } (i,j)} [x^{m-t}]F_j(x)n^{t}
\end{aligned}
$$

直接带入 $x=1$，得：

$$
\begin{aligned}
G(1)&=\sum_{t\text{ is border of } (i,j)} F_j(1)n^{t}\\
0&=-G(1)+\sum_{t\text{ is border of } (i,j)} F_j(1)n^{t}
\end{aligned}
$$

对于每一个 $i$ 都有一个等式，变量有 $G(1),F_1(1),\dots F_k(1)$ 共 $k+1$ 个，等式有 $k$ 条，只需要加上：

$$
\sum_{i=1}^k F_i(1)=1
$$

即可。高斯消元 $\mathcal O(n^3)$。注意第 $k+1$ 元我们这里系数为 $-1$，右侧值为 $0$。

#### 对于此题的特殊处理

你会发现，我们上面假定一个点只有 $\frac{1}{m}$ 的概率，但这无法正常通过这道题。上面的 $n^t$ 本质是 $\left(\frac{1}{n}\right)^{-t}$，当每个位置不一样时，一个点的位权就是一个字符串出现的概率乘以前缀的乘积，你也可以把 $n^{-m}$ 的一系列推导看作区间概率积，那么就能正确计算出现概率了。

要特殊处理概率为 $0$ 的情况以及全部概率都为 $0$ 的情况。

:::success[Code]
```cpp
// Problem: Luogu P6125
// Memory:  125 MiB
// Time:    1000 ms
// Author:  Ivan422(Exfish)

// #define FileIO
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define db double
#define fi first
#define se second
#define il inline
bool stMem; double stT=clock();
const int N=305+10;
const ll P=998244353;
il ll qp(ll a,ll b=P-2){
	ll res=1;
	for(;b;b>>=1,a=(a*a)%P) if(b&1) res=(res*a)%P;
	return res;
}
// ---------------------------------------------------- //
int k,m,n; ll h[N][N], hp[N]; db pw[N], q[N][N];
string s[N];
db gauss[N][N], p[N];
il bool isborder[N][N][N];
il ll get_hash_val(int string_id,int l,int r){
	if(l>r) return 0;
	return (h[string_id][r]-h[string_id][l-1]*hp[r-l+1]%P+P)%P;
}
il bool check_border(int i,int j,int t){
	return get_hash_val(i,1,t)==get_hash_val(j,m-t+1,m);
}
namespace calc{
	db a[N][N], ans[N];
	il void run_gauss(int n){
		for(int i=1;i<=n;++i)
		    for(int j=1;j<=n+1;++j) a[i][j]=gauss[i][j];
		for(int i=1;i<=n;++i){
		    int max_poi=i;
		    for(int j=i+1;j<=n;++j) if(fabs(a[j][i])>fabs(a[max_poi][i])) max_poi=j;
		    if(i^max_poi) swap(a[i], a[max_poi]);
		    db div=a[i][i];
		    for(int j=i;j<=n+1;++j) a[i][j]/=div;
		    for(int j=i+1;j<=n;++j){
		        div=a[j][i];
		        for(int k=i;k<=n+1;++k) a[j][k]-=a[i][k]*div;
		    }
		}
		ans[n]=a[n][n+1];
		for(int i=n-1;i;--i){
		    ans[i]=a[i][n+1];
		    for(int j=i+1;j<=n;++j) ans[i]-=ans[j]*a[i][j];
		}	
		return;
	}
}
// ---------------------------------------------------- //
il void solve(){
	cin>>k>>m>>n; pw[0]=1; hp[0]=1;
	for(int i=1;i<=m;++i) pw[i]=pw[i-1]*n, hp[i]=hp[i-1]*n%P; 
	for(int i=0;i<n;++i){ int x,y; cin>>x>>y; p[i]=(db)x/y; }
	for(int i=1;i<=k;++i){
		cin>>s[i]; s[i]=" "+s[i]; q[i][0]=1;
		for(int j=1;j<=m;++j) 
			h[i][j]=(h[i][j-1]*n+(s[i][j]-'A'))%P,
			q[i][j]=(q[i][j-1]*p[s[i][j]-'A']);
	}
	bool notwin=1;
	for(int i=1;i<=k;++i){
		if(q[i][m]<1e-11){ gauss[i][i]=1; continue; }
		notwin=0;
		for(int j=1;j<=k;++j) for(int t=1;t<=m;++t) 
			if(check_border(i,j,t)) gauss[i][j]+=1/q[i][t];
		gauss[i][k+1]=-1, gauss[i][k+2]=0;
	}		
	if(notwin){ for(int i=1;i<=k;++i) cout<<"0.00\n"; return; }
	for(int i=1;i<=k;++i){ gauss[k+1][i]=1; } gauss[k+1][k+2]=1; // 那条额外的式子
	calc::run_gauss(k+1); // k+1 元，k+2 列为方程的值
	for(int i=1;i<=k;++i)
		printf("%.2lf\n",fabs(calc::ans[i]));	
	return;
}
// ---------------------------------------------------- //
bool edMem;
int main(){
	#ifdef FileIO
		freopen("file.in","r",stdin);
		freopen("file.out","w",stdout);
	#endif
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int T=1; // cin>>T;
	while(T--) solve();
	cerr<<"\n";
	cerr<<"[Info] End Of Running. \n";
	cerr<<"       Time Used   : "<<(clock()-stT)/CLOCKS_PER_SEC*1000.00<<" ms\n";
	cerr<<"       Memory Used : "<<(&stMem-&edMem)/1048576.00<<" Mib\n";
	return 0;
}
```

:::
