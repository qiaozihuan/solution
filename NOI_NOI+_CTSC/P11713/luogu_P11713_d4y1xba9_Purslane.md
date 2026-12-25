# Solution

显然可以将 $S$ 替换为 $S$ 的线性基。

考虑将 $x^k$ 展开，即选择 $k$ 个二进制位（可重复），问有多少种方案能使最终异或结果包含这 $k$ 个位。

再做一次线性基，很容易计算出方案数（注意把值域缩成 $2^k$）。总复杂度是 $O(\log^k V(k\log V+k 2^k))$，显然足以通过（常数小）。

不过你发现你不能取模。难道要实现高精度小数吗？

实际上选取方案的个数必定为 $2^{n-k}$ 的倍数，而选 $k$ 个不同的二的幂乘起来是 $2^\binom{k}{2}$ 的倍数，所以二倍答案一定是整数，可以直接乘 $2$ 预处理。

注意输入可能爆 `long long`，要开 `unsigned long long`。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ull unsigned long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=100000+10;
int n,k,C[10][10];
ull bs[100],a[MAXN],res;
void get_res(vector<int>& id,int dep,int cnt,int ad,int mul) {
	if(dep==id.size()) {
		if(cnt==k) return res+=mul*(1ull<<ad),void();
		return ;
	}
	ffor(i,1,k-(id.size()-dep)+1) get_res(id,dep+1,cnt+i,ad+id[dep]*i,mul*C[cnt+i][i]);
	return ;
}
int ins[10];
void INS(int v) {
	roff(i,4,0) if(v&(1<<i)) {
		if(ins[i]) v^=ins[i];
		else return ins[i]=v,void();
	}
	return ;
}
int cnt=0;
void calc(int st) {
	++cnt;
	vector<int> pos;
	ffor(i,0,4) ins[i]=0;
	ffor(j,0,63) if(st&(1ull<<j)) pos.push_back(j);
	ffor(i,1,n) {
		int v=0,tot=0;
		for(auto j:pos) {
			if(a[i]&(1ull<<j)) v+=(1<<tot);
			tot++;
		}
		INS(v);
	}
	int ok=0,v=0;
	roff(i,pos.size()-1,0) if(!(v&(1<<i))) v^=ins[i];
	if(v!=(1<<pos.size())-1) return ;
	int pw=1;
	ffor(j,0,4) if(ins[j]) pw--;
	get_res(pos,0,0,pw,1);
	return ;
}
int hp=0;
void dfs(int u,ull st) {
	if(__builtin_popcountll(st)>k) return ;
	if(u==hp+1) return calc(st),void();
	dfs(u+1,st),dfs(u+1,st|(1ll<<u));
	return ;
}
void insert(ull v) {
	roff(i,63,0) if(v&(1ull<<i)) {
		if(bs[i]) v^=bs[i];
		else return bs[i]=v,void();
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	ffor(i,0,9) {C[i][0]=1;ffor(j,1,i) C[i][j]=C[i-1][j]+C[i-1][j-1];}
	cin>>n>>k;
	ffor(i,1,n) {ull v;cin>>v,insert(v);}
	n=0;
	ffor(i,0,63) if(bs[i]) a[++n]=bs[i],hp=i;
	dfs(0,0);
	if(res%2==0) cout<<res/2;
	else cout<<res/2<<".5";
	return 0;
}
```
