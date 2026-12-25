> 眩しさだけは、忘れなかった

---

首先考虑 $f_B(N)$ 怎么算，一个显然的贪心是从低位往高位能合并尽量合并，这样不仅保证了位数最小并且高位数码尽量小。

考虑把答案拆成 $\sum_{i=1}^{R}f_B(i)-\sum_{i=1}^{L-1}f_B(i)$，从低位到高位数位 dp。

先考虑特殊性质 B，即不用考虑数位 dp 的限制。一个朴素的式子是设 $g_{i,j,k}$ 为已经放了前 $i$ 个数，当前位贪心合并的和为 $j$，目前的 $ans$ 到了第 $k$ 位的方案数，$f_{i,j,k}$ 为已经确定的位的权值和。

注意到 $k$ 这一位没什么用，可以直接乘到 $g$ 的系数里，所以把 $g_{i,j}$ 改为 $\sum B^k$ 的贡献，即可省掉一维。

有如下转移

$$
f_{i,j} = \sum_{k=0}^jf_{i-1,k}+\sum_{k=B-j}^{B-1}f_{i-1,k}+g_{i-1,k}\times k
$$
$$
g_{i,j} = \sum_{k=0}^jg_{i-1,k}+\sum_{k=B-j}^{B-1}g_{i-1,k}\times B
$$

答案是 $\sum_{i=0}^{B-1}f_{n,i}+g_{n,i}\times i$。

写三个前缀和数组优化可做到 $O(nB)$。

加入数位 dp 限制后，我们要额外记录一维 $0/1$ 表示当前维护的末 $i$ 位是否大于限制上限的末 $i$ 位，转移细节有点多，具体见代码。

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define fi first
#define se second
#define mk make_pair
#define pii pair<int,int> 
using namespace std;
ll read(){
	ll X = 0,r = 1;
	char ch = getchar();
	while(!isdigit(ch) && ch != '-') ch = getchar();
	if(ch == '-') r = -1,ch = getchar();
	while(isdigit(ch)) X = X*10+ch-'0',ch = getchar();
	return X*r;
}
const int N = 1e7+10;
const int M = 1e6+10;
const int mod = 998244353;
int B;
int nl,nr,L[N],R[N];
ll f[2][M][2],g[2][M][2];
ll sf[M][2],sg[M][2],sum[M][2];
inline void add(ll &x,ll y){
	x = ((x+y)%mod+mod)%mod;
}
ll work(int n,int *a){
	for(int c=0;c<=1;c++)
		for(int j=0;j<=B;j++) f[c][j][0] = f[c][j][1] = g[c][j][0] = g[c][j][1] = 0;
	f[0][0][0] = 0; g[0][0][0] = 1;
	for(int i=1;i<=n;i++){
		int c = i & 1;
		for(int j=0;j<=B;j++) f[c][j][0] = f[c][j][1] = g[c][j][0] = g[c][j][1] = 0;
		for(int k=0;k<=1;k++){
			sf[0][k] = f[c^1][0][k];
			sg[0][k] = g[c^1][0][k];
			sum[0][k] = 0;
		}
		for(int j=1;j<=B;j++){
			for(int k=0;k<=1;k++){
				sf[j][k] = (f[c^1][j][k]+sf[j-1][k])%mod;
				sg[j][k] = (g[c^1][j][k]+sg[j-1][k])%mod;
				sum[j][k] = (g[c^1][j][k]*j+sum[j-1][k])%mod;
			}
		}
		int x = a[i];
		for(int j=0;j<B;j++){
			add(g[c][j][0],(sg[j][0]-(j >= x ? sg[j-x][0] : 0)+
						  	sg[j][1]-(j >= x ? sg[j-x][1] : 0)));
			if(j >= x){
				add(g[c][j][0],g[c^1][j-x][0]);
				add(g[c][j][1],g[c^1][j-x][1]);
			}
			if(j > x){
				add(g[c][j][1],sg[j-x-1][0]+sg[j-x-1][1]);
			}

			if(j < x){
				add(g[c][j][0],(sg[B-1][0]-sg[B-j-1][0])*B+(sg[B-1][1]-sg[B-j-1][1])*B);
			}
			if(j == x){
				add(g[c][j][0],(sg[B-1][0]-sg[B-j-1][0])*B);
				add(g[c][j][1],(sg[B-1][1]-sg[B-j-1][1])*B);
			}
			if(j > x){
				add(g[c][j][1],(sg[B-1][0]-sg[B-j-1][0])*B+(sg[B-1][1]-sg[B-j-1][1])*B);
			}



			add(f[c][j][0],(sf[j][0]-(j >= x ? sf[j-x][0] : 0)+
						  	sf[j][1]-(j >= x ? sf[j-x][1] : 0)));
			if(j >= x){
				add(f[c][j][0],f[c^1][j-x][0]);
				add(f[c][j][1],f[c^1][j-x][1]);
			}
			if(j > x){
				add(f[c][j][1],sf[j-x-1][0]+sf[j-x-1][1]);
			}
			if(j < x){
				add(f[c][j][0],(sf[B-1][0]-sf[B-j-1][0])+(sf[B-1][1]-sf[B-j-1][1]));
				add(f[c][j][0],(sum[B-1][0]-sum[B-j-1][0])+(sum[B-1][1]-sum[B-j-1][1]));
			}
			if(j == x){
				add(f[c][j][0],(sf[B-1][0]-sf[B-j-1][0]));
				add(f[c][j][1],(sf[B-1][1]-sf[B-j-1][1]));
				add(f[c][j][0],(sum[B-1][0]-sum[B-j-1][0]));
				add(f[c][j][1],(sum[B-1][1]-sum[B-j-1][1]));
			}
			if(j > x){
				add(f[c][j][1],(sf[B-1][0]-sf[B-j-1][0])+(sf[B-1][1]-sf[B-j-1][1]));
				add(f[c][j][1],(sum[B-1][0]-sum[B-j-1][0])+(sum[B-1][1]-sum[B-j-1][1]));
			}
		}
	}
	ll res = 0;
	for(int i=0;i<B;i++){
		add(res,(f[n&1][i][0]+g[n&1][i][0]*i)%mod);
	}
	return res;
}
ll get(){
	ll now = 0,x = 1,res = 0;
	for(int i=1;i<=nl;i++){
		if(now+L[i] < B) now += L[i];
		else{
			res = (res+now*x)%mod;
			x = x*B%mod;
			now = L[i];
		}
	}
	res = (res+now*x)%mod;
	return res;
}
void solve(){
	B = read();
	nl = read();
	for(int i=1;i<=nl;i++) L[i] = read();
	nr = read();
	for(int i=1;i<=nr;i++) R[i] = read();
	cout << (work(nr,R)-work(nl,L)+get()+mod)%mod << "\n";
} 
int main(){
	// freopen("pocket.in","r",stdin);
	// freopen("pocket.out","w",stdout);
	int T = read();
	while(T--) solve(); 
	return 0;
}
