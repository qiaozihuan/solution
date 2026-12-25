由于我们发现这个 $n$ 特别的小，于是考虑状压。\
设状态 $f_{s,i}$ 表示此时的状态为 $s$ ，第 $i$ 列放横向的 $1×2$ 矩形的方案数。状态记录上一列每一行是否有伸出来的马卡龙。然后在每个空位考虑放哪种马卡龙即可。\
容易得到转移就是状态中的数构成的一个斐波那契数列。\
显然有 $m$ 这样的行，也就是说我们要把所有的行乘起来。考虑矩阵快速幂。\
本题有些卡常，请优化。
```
#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int M = 8;
const int N = (1 << M) + 1;
const int Mod = 1e9;
int n;
ll m;
ll f[N][10];
struct metrix{
    ll a[N][N];
	ll n,m;
    void clear() {
    	n = (1 << (::n));
    	m = (1 << (::n));
	    memset(a,0ll,sizeof a);
    }
	metrix operator *(const metrix &x) const {
        metrix res;
        res.clear();
        for(int i = 1;i <= n;++ i)
            for(int j = 1;j <= x.m;++ j)
                for(int k = 1;k <= m;++ k) {
                	res.a[i][j] = res.a[i][j] + a[i][k] * x.a[k][j] % Mod;
                	if(res.a[i][j] >= Mod) res.a[i][j] -= Mod;
				}
        return res;
    }
}B;
inline metrix ksm(metrix a,ll b) {
    metrix res;
    res.clear();
    for(int i = 1;i <= (1 << n);i ++) {
		for(int j = 1;j <= (1 << n);j ++) {
			res.a[i][j] = a.a[i][j];
		}
	}
	b --;
    while(b){
        if(b & 1) res = res * a;
        a = a * a;
		b >>= 1;
    } 
	return res;
}
int main(){
	scanf("%d%lld",&n,&m);
	for(int S = 0;S < (1 << n);++ S) {
		f[S][0] = 1;
		for(int i = 1;i <= n;++ i) {
			f[S][i] = f[S][i - 1];
			int s1 = (1 << (i - 1)) & S;
			int s2 = (1 << (i - 2)) & S;
			if(i >= 2 && !s1 && !s2) {
				f[S][i] = f[S][i - 1] + f[S][i - 2];
				if(f[S][i] >= Mod) f[S][i] -= Mod;
			}
		}
	}
	B.n = B.m = (1 << n);
	for(int i = 0;i < (1 << n);++ i) {
		for(int j = 0;j < (1 << n);++ j) {
			if(i & j) B.a[i + 1][j + 1] = 0;
			else B.a[i + 1][j + 1] = f[i | j][n];
		}
	}
	B = ksm(B,m);
	printf("%lld\n",B.a[1][1]);
	return 0;
}
```#include<bits/stdc++.h>
#define ll long long
using namespace std;

const int M = 8;
const int N = (1 << M) + 1;
const int Mod = 1e9;
int n;
ll m;
ll f[N][10];
struct metrix{
    ll a[N][N];
	ll n,m;
    void clear() {
    	n = (1 << (::n));
    	m = (1 << (::n));
	    memset(a,0ll,sizeof a);
    }
	metrix operator *(const metrix &x) const {
        metrix res;
        res.clear();
        for(int i = 1;i <= n;++ i)
            for(int j = 1;j <= x.m;++ j)
                for(int k = 1;k <= m;++ k) {
                	res.a[i][j] = res.a[i][j] + a[i][k] * x.a[k][j] % Mod;
                	if(res.a[i][j] >= Mod) res.a[i][j] -= Mod;
				}
        return res;
    }
}B;
inline metrix ksm(metrix a,ll b) {
    metrix res;
    res.clear();
    for(int i = 1;i <= (1 << n);i ++) {
		for(int j = 1;j <= (1 << n);j ++) {
			res.a[i][j] = a.a[i][j];
		}
	}
	b --;
    while(b){
        if(b & 1) res = res * a;
        a = a * a;
		b >>= 1;
    } 
	return res;
}
int main(){
	scanf("%d%lld",&n,&m);
	for(int S = 0;S < (1 << n);++ S) {
		f[S][0] = 1;
		for(int i = 1;i <= n;++ i) {
			f[S][i] = f[S][i - 1];
			int s1 = (1 << (i - 1)) & S;
			int s2 = (1 << (i - 2)) & S;
			if(i >= 2 && !s1 && !s2) {
				f[S][i] = f[S][i - 1] + f[S][i - 2];
				if(f[S][i] >= Mod) f[S][i] -= Mod;
			}
		}
	}
	B.n = B.m = (1 << n);
	for(int i = 0;i < (1 << n);++ i) {
		for(int j = 0;j < (1 << n);++ j) {
			if(i & j) B.a[i + 1][j + 1] = 0;
			else B.a[i + 1][j + 1] = f[i | j][n];
		}
	}
	B = ksm(B,m);
	printf("%lld\n",B.a[1][1]);
	return 0;
}
