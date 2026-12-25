先介绍一些线性代数的基本知识。

## 矩阵的特征值

### 定义

设 $\mathbf{A}=(a_{i,j})$ 为 $n$ 阶矩阵，如果存在数 $\lambda$ 和 $n$ 维非零列向量 $\mathbf{a}$，使得

:::align{center}

$\mathbf{Aa}=\lambda\mathbf{a}$

:::

则称 $\lambda$ 为 $\mathbf{A}$ 的一个特征值，$\mathbf{a}$ 称为 $\mathbf{A}$ 对应于特征值 $\lambda$ 的特征向量。

将其改写一下，得到

:::align{center}

$(\lambda\mathbf{I-A})\mathbf{a=0}$

:::

这说明 $\mathbf{a}$是 $n$ 元齐次线性方程组 $(\lambda\mathbf{I-A})\mathbf{x=0}$ 的非零解。此方程有非零解的充要条件是系数行列式为零，即

:::align{center}

$|\lambda\mathbf{I-A}|=0$

:::

### 特征值多项式的定义

设 $\mathbf{A}$ 为 $n$  阶矩阵，含有未知量 $\lambda$ 的矩阵 $\lambda\mathbf{I-A}$ 称为 $\mathbf{A}$ 的特征矩阵，其行列式为 $\lambda$ 的 $n$ 次多项式，$|\lambda\mathbf{I-A}|=0$ 称为 $\mathbf{A}$ 的特征方程。

若 $\lambda$ 是矩阵 $\mathbf{A}$ 的一个特征值，则其一定满足 $\mathbf{A}$ 的特征方程。

显然若 $\lambda_{i}(i=1,2,...,n)$ 为矩阵 $\mathbf{A}$ 的特征值，那么其特征多项式为 $\Pi_{i=1}^{n}(\lambda-\lambda_{i})$
。
### 相似矩阵

设 $\mathbf{A}$，$\mathbf{B}$ 为 $n$ 阶矩阵，若存在 $n$ 阶非奇异矩阵 $\mathbf{P}$ 满足

:::align{center}

$\mathbf{P^{-1}AP=B}$

:::

则称矩阵 $\mathbf{A}$ 与矩阵 $\mathbf{B}$ 相似，记作 $\mathbf{A\sim B}$。

### 相似矩阵性质

* 相似矩阵有相同的特征值与特征多项式

* 相似矩阵行列式相等

* 相似矩阵有相同的秩

这里我们来证明一下相似矩阵的特征多项式相等。

设 $\lambda$ 是 $n$ 阶矩阵 $\mathbf{A}$ 的特征值，$n$ 阶矩阵 $\mathbf{B}$ 与矩阵 $\mathbf{A}$ 相似，则有

:::align{center}

$|\lambda\mathbf{I-B}|$

$=|\lambda\mathbf{I-P^{-1}AP}|$

$=|\mathbf{P^{-1}}(\lambda\mathbf{I-A})\mathbf{P}|$

$=|P^{-1}|\cdot|\lambda\mathbf{I-A}|\cdot|P|$

$=|\lambda\mathbf{I-A}|$

:::

得证。

## 本题做法

有一个显然的算法：将任意 $0$ 到 $n+1$ 代入特征多项式，高斯消元求其行列式的值，即特征多项式的值，然后再套个 NTT 就做完了，复杂度 $O(n^4)$。

然而这样并不能通过本题，我们需要一个更强大的算法（不然我前面介绍那么多做什么）。

### 海森堡算法

定义海森堡阵（上海森堡矩阵）$\mathbf{A}=(a_{i,j})$ 为满足若 $i>j+1$ ，则 $a_{i,j}=0$ 的矩阵。

那么这里我们先通过初等变换得到矩阵 $\mathbf{A}$ 的海森堡矩阵。求法跟高斯消元类似，只是每次对其进行相似变换。上文已经证明过，这样的变换不会是特征多项式发生改变。

此时我们定义 $p_i(\lambda)$ 表示矩阵 $\mathbf{A}$ 前 $i$ 行 $i$ 列的特征值多项式，其中 $p_0(\lambda)=1$。

设当前已求解出前 $p_{k-1}(\lambda)$，我们要递推出 $p_k(\lambda)$。

容易想到将 $\det(\mathbf{A}_k)$ 按照最后一列展开得到：

:::align{center}

$p_k(\lambda)=(\lambda-a_{k,k})\det(\mathbf{A}_{k-1})+\sum_{i=1}^{k-1}(-1)^{i+k+1}\cdot a_{i,k}\cdot \det(\mathbf{A}_{k}^{(i,k)}) $

:::

其中 $\mathbf{A}_{k}^{(i,k)}$ 表示删除第 $i$ 行和第 $k$ 列后的子矩阵。

分析该子矩阵，发现其具有分块形状：

:::align{center}

$\mathbf{A}_{k}^{(i,k)}=(\frac{\mathbf{M}}{0 ··· 0 -a_{k,k-1}}) $

:::

其中 $\mathbf{M}$ 为 $\mathbf{A}_{k-1}$ 删除第 $i$ 行后得到的矩阵。

再对 $\mathbf{A}_{k}^{(i,k)}$ 按最后一行展开，就得到其递推式：

:::align{center}

$\det(\mathbf{A}_{k}^{(i,k)})=-a_{k,k-1}\cdot\det(\mathbf{A}_{k-1}^{(i,k-1)}) $

:::

得到递推式之后，我们容易求出 $\det(\mathbf{A}_{k}^{(i,k)})$ 的通项为：

:::align{center}

$\det(\mathbf{A}_{k}^{(i,k)})=(-1)^{k-i}(\Pi_{j=i+1}^{k}a_{j,j-1})p_{i-1}(\lambda)$

:::

再将上述结果带回第一步的展开式，即可得出 $p_{k}(\lambda)$ 的递推式为：

:::align{center}

  $p_{k}(\lambda)=(\lambda-a_{k,k})p_{k-1}(\lambda)-\sum_{i=1}^{k-1}a_{i,k}(\Pi_{j=i+1}^{k}a_{j,j-1})p_{i-1}(\lambda) $

:::

做完了！时间复杂度 $O(n^3)$。

## 代码
```cpp
#include <bits/stdc++.h>
#define int long long 
using namespace std;
constexpr int N=505,mod=998244353;
int n,c[N][N],ans[N][N];

int qpow(int a,int b,int res=1){
	while(b){
		if(b&1) res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}

void Hessenberg(int a[N][N]){
	for(int i=1;i<n;i++){
		int w=-1;
		for(int j=i+1;j<=n;j++)
			if(a[j][i]){w=j;break;}
		if(w==-1) continue;
		swap(a[i+1],a[w]);
		for(int j=1;j<=n;j++) swap(a[j][w],a[j][i+1]);
		for(int j=i+2;j<=n;j++){
			int t=a[j][i]*qpow(a[i+1][i],mod-2)%mod;
			for(int k=1;k<=n;k++) a[j][k]=(a[j][k]-t*a[i+1][k]%mod+mod)%mod;
			for(int k=1;k<=n;k++) a[k][i+1]=(a[k][i+1]+t*a[k][j]%mod)%mod;
		}
	}
	return;
}//求海森堡阵

void Solve(){
	ans[0][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=1;j<i;j++){
			int t=c[j][i];
			for(int k=j;k<i;k++) t=t*c[k+1][k]%mod;
			for(int k=0;k<=n;k++) ans[i][k]=(ans[i][k]-t*ans[j-1][k]%mod+mod)%mod;
		}
		for(int j=1;j<=n;j++) ans[i][j]=(ans[i][j]+ans[i-1][j-1])%mod;
		for(int j=0;j<=n;j++) ans[i][j]=(ans[i][j]-c[i][i]*ans[i-1][j]%mod+mod)%mod;
	}
	return;
}//递推，套公式即可

signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i=1;i<=n;i++)
		for(int j=1;j<=n;j++) cin >> c[i][j];
	Hessenberg(c),Solve();
	for(int i=0;i<=n;i++) cout << ans[n][i] <<" ";
	return 0;
}
