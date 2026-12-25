# Solution

Reunite 推荐的题目。

发现这个随机运算没有任何规律可言，考虑直接解出一些东西。

我们相当于知道了这个变量操作若干次之后模一个数的值。设模数是 $x = 2^a b$，其中 $b$ 是奇数，我们可以得到当前变量二进制下后 $a$ 位的值。

显然当前变量的每一位是 $x$ 某些位组合而成的，可以得到很多线性方程组。

$n \ge 50$ 的时候，解的组数不算太多，可以直接枚举。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10;
int n,res[MAXN],val[MAXN],a[MAXN],rev[MAXN],le=64;
bitset<70> bt[70],eq[70];
uint64_t rand(uint64_t &x) {//this is a xor-shift random generator
    x ^= x << 13;
    x ^= x >> 7;
    x ^= x << 17;
    return x;
}
void insert(bitset<70> f,int v) {
	roff(i,63,0) if(f[i]) {
		if(eq[i][i]) f^=eq[i],v^=val[i];
		else return le--,eq[i]=f,val[i]=v,void();
	}
	return ;
}
void lm(int d) {
	ffor(i,0,63-d) bt[i]=bt[i]^bt[i+d];
	return ;	
}
void rm(int d) {
	roff(i,63,d) bt[i]=bt[i]^bt[i-d];
	return ;	
}
void dfs(int u,uint64_t x) {
	if(u==64) {
		uint64_t ox=x;
		ffor(i,1,n) if(rand(x)%i!=res[i]) return ;	
		cout<<ox;
		exit(0);
	}
	if(eq[u][u]) {
		int op=val[u];
		ffor(j,0,u-1) if(eq[u][j]&&(x&(1ll<<j))) op^=1;
		if(op) x+=(1ll<<u);
		dfs(u+1,x);
	}
	else dfs(u+1,x+(1ll<<u)),dfs(u+1,x);
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n;
	ffor(i,1,n) cin>>a[i],rev[a[i]]=i;
	ffor(i,0,63) bt[i][i]=1;
	roff(i,n,1) res[i]=rev[i]-1,rev[a[i]]=rev[i],swap(a[i],a[rev[i]]);
	ffor(i,1,n) { 
		rm(13),lm(7),rm(17);
		ffor(j,0,30) if((i&(1<<j))==0) {
			insert(bt[j],!!(res[i]&(1<<j)));
			if(le==0) break ;
		}
		else break ;
	}
	dfs(0,0);
	return 0;
}
```
