先求 $f_n$。可以直接 dp，有 $f_n=\sum_{i=1}^m f_{n-i}$。注意到 $m\le 5$，不难想到矩阵加速。

$$
\begin{bmatrix}
f_{n-1}&f_{n-2}&\cdots&f_{n-m}
\end{bmatrix}
\begin{bmatrix}
1&1\\1&&1\\\vdots&&&\ddots\\1&&&&1
\end{bmatrix}
=
\begin{bmatrix}
f_{n}&f_{n-1}&\cdots&f_{n-m-1}
\end{bmatrix}
$$

设上文转移矩阵为 $B$，则 $f_n=(B^n)_{0,0}$。

接下来考虑如何求 $g$，可以将答案表示为矩阵 $\displaystyle\sum_{a_1=1,a_i<a_{i+1},a_k=n}B^{\sum_{i=1}^{k-1}{\text{calc}(s[a_i,a_{i+1}])}}$ 的第 $0,0$ 项。其中 $\text{calc}(s[l,r])$ 表示将字符串 $s[l,r]$ 转为数字。将上式转为 $\displaystyle\sum_{a_1=1,a_i<a_{i+1},a_k=n}\prod_{i=1}^{k-1}B^{\text{calc}(s[a_i,a_{i+1}])}$，根据矩阵加法与乘法的分配律，不难想到 dp。设 $G_i$ 表示考虑到 $i$ 并且最后一段以 $i$ 结尾时，上式的结果。转移就是 $G_i\times B^{\text{calc}(s[i+1,j])}\to G_j$。

直接转移，并用矩阵快速幂计算 $B^x$ 的复杂度是 $\mathcal{O}(n^2m^3\log V)=\mathcal{O}(n^3m^3)$ 的，其中 $V$ 表示 $\text{calc}(s[l,r])$ 的最大值。这是不可接受的，考虑继续优化。注意到上文转移枚举 $j$ 时，$j$ 变化一位，乘上的 $B^x$ 会多形如 $B^{z\times10^y}$，其中 $z\in[0,9]$。于是先预处理出 $B^{z\times10^y}$，就可以省下 $\mathcal{O}(\log V)$，做到 $\mathcal{O}(n^2m^3)$。

:::info[code]
```cpp
#include<bits/stdc++.h>
#define pb emplace_back
using namespace std;
typedef long long ll;
typedef double db;
const ll maxn=507,ee=1e18,p=998244353;
ll n,m,a[maxn];
void ups(ll &a,ll b){a=(a+b>=p)?(a+b-p):(a+b);}
struct Mat{
	ll a[5][5];
	Mat(void){
		for(ll i=0;i<m;i++){
			for(ll j=0;j<m;j++) a[i][j]=0;
		}
	}
	void init(void){
		for(ll i=0;i<m;i++){
			for(ll j=0;j<m;j++) a[i][j]=0;
		}
		for(ll i=0;i<m;i++) a[i][i]=1;
	}
	Mat operator*(Mat &o){
		Mat res;
		for(ll i=0;i<m;i++)for(ll j=0;j<m;j++){
			for(ll k=0;k<m;k++){
				ups(res.a[i][j],a[i][k]*o.a[k][j]%p);
			}
		}
		return res;
	}
	void operator+=(Mat o){
		for(ll i=0;i<m;i++){
			for(ll j=0;j<m;j++) ups(a[i][j],o.a[i][j]);
		}
	}
}B,G[maxn][10],F[maxn];
Mat mapow(Mat a,ll b){
	Mat E=a;
	for(b--;b;b>>=1,a=a*a)if(b&1) E=E*a;
	return E;
}
ll Ff(ll x){
	if(x==0) return 1;
	Mat res;
	res=mapow(B,x);
	return res.a[0][0];
}
int main(void){
    //freopen("data.in","r",stdin);
    //freopen("data.out","w",stdout);
    ios::sync_with_stdio(0);
    string s;
    cin>>s>>m,n=s.length();
    for(ll i=0;i<n;i++) a[i+1]=s[i]-'0';
   	for(ll i=0;i<m-1;i++) B.a[i][0]=B.a[i][i+1]=1;
    B.a[m-1][0]=1;
	for(ll i=0;i<m;i++) G[0][0].a[i][i]=1;
	for(ll i=1;i<=9;i++) G[0][i]=G[0][i-1]*B;
	for(ll i=1;i<=n;i++){
		for(ll j=0;j<m;j++) G[i][0].a[j][j]=1;
		G[i][1]=mapow(G[i-1][1],10);
		for(ll j=2;j<=9;j++) G[i][j]=G[i][j-1]*G[i][1];
	}
	reverse(a+1,a+1+n);
	F[0].a[0][0]=1;
	Mat cur;
	for(ll i=0;i<=n;i++){
		cur.init();
		for(ll j=i+1;j<=n;j++){
			cur=cur*G[j-i-1][a[j]];
			F[j]+=F[i]*cur;
		}
	}
	cout<<F[n].a[0][0]<<"\n";
    return 0;
}
```
:::
