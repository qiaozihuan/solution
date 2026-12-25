简单 DP。


***

先考虑 $f$ 如何计算，容易得到转移：

$$
f_i=\sum_{j=i-k}^{i-1}{f_j}
$$

由于 $m$ 很小，用矩阵快速幂转移。我们构造一个转移矩阵（以 $m=3$ 举例）：

$$
Base=\begin{bmatrix} 0&0&1 \\1&0&1 \\0&1&1
\end{bmatrix}
$$

设 $f$ 为 $1\times m$ 的向量矩阵，则转移为 $f_i=f_j \times Base^{i-j}$。

然后思考 $g$ 的求法，设 $g_i$ 表示考虑完前 $i$ 位后，所有可能拆分得到的 $f$ 向量的和。根据矩阵乘法的分配率，可得转移：

$$
g_i=\sum_{j=0}^{i-1}{g_j \times f_{a[j+1,i]}}
$$

全部使用矩阵乘法转移即可，$f_{a[i,j]}$ 需要预处理，时间复杂度 $O(|s_0|^2 m^3)$。

Code：

```cpp
/*

		2025.10.12

  * Happy Zenith Noises *

*/
#include<bits/stdc++.h>
#define int long long
#define fi first
#define se second
#define pb push_back
using namespace std;
typedef pair<int,int>P;
const int MAXN=505,mod=998244353;
int n,m;
string t;
struct node{
	int n,m,a[6][6];
	void init(){n=::m,m=::m;memset(a,0,sizeof(a));}
	void init2(){n=::m,m=::m;memset(a,0,sizeof(a));for(int i=1;i<=n;i++)a[i][i]=1;}
	node operator *(const node &y)const{
		node ans;ans.n=n,ans.m=y.m;memset(ans.a,0,sizeof(ans.a));
		for(int i=1;i<=n;i++)for(int j=1;j<=y.m;j++)for(int k=1;k<=m;k++)ans.a[i][j]=(ans.a[i][j]+a[i][k]*y.a[k][j])%mod;
		return ans;
	}
	node operator +(const node &y)const{
		node ans=y;
		for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)ans.a[i][j]=(ans.a[i][j]+a[i][j])%mod;
		return ans;
	}
}f[MAXN][MAXN],g[MAXN],base;
node pw(node x,int t){
	node ans;ans.init2();
	while(t--)ans=ans*x;
	return ans;
}
signed main(){
	ios::sync_with_stdio(0);cin.tie(nullptr);
	cin>>t>>m;n=t.size();t=" "+t;
	base.init();
	for(int i=1;i<=m;i++)base.a[i][m]=1;
	for(int i=2;i<=m;i++)base.a[i][i-1]=1;
	for(int i=1;i<=n;i++)f[i][i-1].init2();
	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++){
			f[i][j]=pw(f[i][j-1],10)*pw(base,t[j]-'0');
		}
	}
	for(int i=0;i<=n;i++)g[i].n=1,g[i].m=m;
	g[0].a[1][m]=1;
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++){
			g[i]=g[i]+(g[j]*f[j+1][i]);
		}
	}
	cout<<g[n].a[1][m];
	return 0;
}
```
