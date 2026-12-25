[题目链接](https://www.luogu.com.cn/problem/P6835)

## 思路

显然期望 dp，设 $f_i$ 表示从 $i$ 号台阶到 $n+1$ 号台阶的期望步数。则显然有式（其中 $d_i$ 表示 $i$ 号点开始的返祖边的数量，$i\to j$ 表示存在一条从 $i$ 到 $j$ 的边）：

$$
f_i=1+\sum\limits_{i\to j}\dfrac{f_j}{d_i+1}
$$

将 $i\to i+1$ 的边单独计算，得到：

$$
f_i=1+\dfrac{f_{i+1}}{d_i+1}+\sum\limits_{i\to j,j\ne i+1}\dfrac{f_j}{d_i+1}
$$

整理，得：

$$
(d_i+1)f_i=d_i+1+f_{i+1}+\sum\limits_{i\to j,j\ne i+1}f_j
$$

由此，可得到：

$$
f_{i+1}=(d_i+1)f_i-(d_i+1)-\sum\limits_{i\to j,j\ne i+1}f_j
$$

此式对于 $1\le i\le n$ 成立，边界情况为 $f_{n+1}=0$，答案即为 $f_1$ 的值。

设 $f_1=x$。由于上式中 $j\le i$ 必成立，故显然对于 $2\le i\le n+1$，$f_i$ 均可表示成 $f_i=k_ix+b_i$ 的形式，其中 $k_i,b_i$ 均可算出（详见代码）。

由 $f_{n+1}=0$ 即 $k_{n+1}x+b_{n+1}=0$，容易解出 $f_1=x$ 的值。

## Code

```cpp
#include<bits/stdc++.h>
#define eps 1e-6
#define MOD 998244353
#define inf 0x3f3f3f3f
#define INF 0x3f3f3f3f3f3f3f3f
#define pi 3.14159265358979323846
using namespace std;
typedef long long LL;
typedef long double LD;
typedef unsigned long long ULL;
typedef pair<int,int> pii;
typedef pair<LL,LL> pLL;// kx+b
typedef complex<LD> cp;
#define fi first
#define se second
#define MAXN 1000005
int n,m;
vector<int>v[MAXN];
pLL f[MAXN];// 表示 f_i=kx+b 的 {k,b}
pLL operator%(pLL a,LL b){return {a.fi%b,a.se%b};}
pLL operator+(pLL a,pLL b){return pLL{a.fi+b.fi,a.se+b.se}%MOD;}
pLL operator-(pLL a,pLL b){return pLL{a.fi-b.fi+MOD,a.se-b.se+MOD}%MOD;}
pLL operator*(pLL a,LL b){return pLL{a.fi*b,a.se*b}%MOD;}
// 重载运算符，方便计算 kx+b 的相加
LL ksm(LL a,int b){// 快速幂
	LL res=1;
	while(b){
		if(b&1)res=res*a%MOD;
		a=a*a%MOD,b/=2;
	}
	return res;
}
void solve(){
	int id;cin>>id>>n>>m;
	for(int i=1;i<=m;i++){
		int a,b;cin>>a>>b;
		v[a].push_back(b);
	}
	f[1]={1,0};// f_1=x
	for(int i=1;i<=n;i++){
		f[i+1]=f[i]*(v[i].size()+1)-pLL{0,v[i].size()+1};
		// 前半部分，d_i=v[i].size()
		for(int j:v[i])f[i+1]=f[i+1]-f[j];
		// 后半部分
	}
	auto [k,b]=f[n+1];
	// f_{n+1}=kx+b=0
	// x=-b/k
	cout<<(MOD-b)%MOD*ksm(k,MOD-2)%MOD;
}
signed main(){
	int T=1;//cin>>T;
	while(T--)solve();
	return 0;
}
```
