被资本做局了，感觉 T3 和 T4 都小于 T2 啊。

第一步先转成期望。

首先随机交换两个数有一个套路就是对于每个数对，设这个数对刚开始是 $a_x$,$a_y$。设 $?$ 表示对于所有 $i \neq x,y$ 的 $a_i$ 中均匀随机选了一个数。那么我们只需要关心七种情况，分别是: 

- $a_x,a_y$

- $a_y,a_x$

- $a_x,?$

- $a_y,?$

- $?,a_x$

- $?,a_y$

- $?,?$

对于这七种情况，算出两两之间的转移系数是简单的，所以可以矩阵快速幂，算出每种情况的概率。

然后先想一个 $O(n^2)$ 的暴力，就是枚举每个位置对 $(i,j)$，算出对于每种情况贡献的概率，然后用期望的线性性加起来。

然后发现唯一需要算的东西就是对于所有 $i$，满足在初始序列下，$(i,j)$ 是不和谐对的方案数。其中 $i<j,i>j$ 需要分别算。这部分是简单的，可以主席树维护。

然后就做完了。主要是推式子，建议先写个暴力然后去一步步优化，会好调试很多。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
char buf[1<<21],*p1,*p2;
#define gc() getchar()
template <typename T>
inline void read(T& x){
    x = 0;
    int f = 1;
    char ch = gc();
    while(!isdigit(ch)){
        if(ch == '-') f = -1;
        ch = gc();
    }
    while(isdigit(ch)){
        x = (x << 1) + (x << 3) + ch - '0';
        ch = gc();
    }
    x *= f;
}
const int INF = 1e18 + 7;
const int MOD = 998244353;
int qpow(int a,int b){
	a %= MOD;
	int res = 1;
	for( ; b; b >>= 1){
		if(b & 1) res = (res * a) % MOD;
		a = (a * a) % MOD;
	}
	return res;
}
/*
void init(){
	inv[1] = 1;
	for(int i = 2; i <= N; i++) inv[i] = (MOD - MOD / i) * inv[MOD % i] % MOD;
	fac[0] = 1;
	for(int i = 1; i <= N; i++) fac[i] = fac[i - 1] * i % MOD;
	ifac[N] = qpow(fac[N],MOD - 2);
	for(int i = N - 1; i >= 0; i--) ifac[i] = ifac[i + 1] * (i + 1) % MOD;
}
*/
/*
struct edge{
	int to,nxt;
}e[200010];
int nE = 0,hd[200010];
void add(int u,int v){
	e[++nE] = (edge){v,hd[u]};
	hd[u] = nE;
}
int fa[200010],cnt;
int Find(int i){
	return fa[i] == i ? i : fa[i] = Find(fa[i]);
}
void Unite(int u,int v){
	u = Find(u),v = Find(v);
	if(u == v) return;
	fa[u] = v;
	cnt--;
}
int bit[200010];
int LSB(int i){
	return i & (-i);
}
void upd(int i,int v){
	while(i <= n){
		bit[i] += v;
		i += LSB(i);
	}
}
int psq(int i){
	int res = 0;
	while(i){
		res += bit[i];
		i -= LSB(i);
	}
	return res;
}
*/
int n,m,x,y;
int a[200010],b[200010];
struct Matrix{
	int v[7][7];
}G[32],tmp;
Matrix operator *(const Matrix& A,const Matrix& B){
	Matrix C;
	memset(C.v,0,sizeof(C.v));
	for(int i = 0; i < 7; i++){
		for(int j = 0; j < 7; j++){
			for(int k = 0; k < 7; k++) (C.v[i][j] += A.v[i][k] * B.v[k][j] % MOD) %= MOD;
		}
	}
	return C;
}
int ALL[200010];
int rt[200010],val[6400010],ls[6400010],rs[6400010],tot = 0;
int New(int i){
	tot++;
	val[tot] = val[i],ls[tot] = ls[i],rs[tot] = rs[i];
	return tot;
}
void upd(int& i,int l,int r,int pos){
	i = New(i);
	val[i]++;
	if(l == r) return;
	int mid = (l + r) >> 1;
	if(pos <= mid) upd(ls[i],l,mid,pos);
	else upd(rs[i],mid + 1,r,pos);
}
int query(int i,int l,int r,int ql,int qr){
	if(!i || ql > qr) return 0;
	if(ql <= l && r <= qr) return val[i];
	int mid = (l + r) >> 1,res = 0;
	if(ql <= mid) res += query(ls[i],l,mid,ql,qr);
	if(qr > mid) res += query(rs[i],mid + 1,r,ql,qr);
	return res;
}
int QUERY(int L,int R,int l,int r){
	if(L > R) return 0;
	return query(rt[R],1,500000,l,r) - query(rt[L - 1],1,500000,l,r);
}
int Qr(int i){
	int L = i + 1,R = min(n,i + x);
	int ql = max(1LL,a[i] - y + 1),qr = min(500000LL,a[i] + y - 1);
	return QUERY(L,R,ql,qr);
}
int Ql(int i){
	int L = max(1LL,i - x),R = i - 1;
	int ql = max(1LL,a[i] - y + 1),qr = min(500000LL,a[i] + y - 1);
	return QUERY(L,R,ql,qr);
}
signed main(){
	read(n),read(m),read(x),read(y);
	for(int i = 1; i <= n; i++) read(a[i]),b[i] = a[i],rt[i] = rt[i - 1],upd(rt[i],1,500000,a[i]);
	if(n == 2){
		if(abs(a[1] - a[2]) >= y) printf("1");
		else printf("0");
		return 0;
	}
	memset(G[0].v,0,sizeof(G[0].v));
	int ALlL = n * (n - 1) / 2 % MOD;
	int ALLinv = qpow(ALlL,MOD - 2);
	G[0].v[0][0] = ((n - 2) * (n - 3) / 2 % MOD) * ALLinv % MOD;
	G[0].v[0][1] = ALLinv;
	G[0].v[0][2] = (n - 2) * ALLinv % MOD;
	G[0].v[0][5] = (n - 2) * ALLinv % MOD;
	G[0].v[1][0] = ALLinv;
	G[0].v[1][1] = ((n - 2) * (n - 3) / 2 % MOD) * ALLinv % MOD;
	G[0].v[1][3] = (n - 2) * ALLinv % MOD;
	G[0].v[1][4] = (n - 2) * ALLinv % MOD;
	G[0].v[2][0] = ALLinv;
	G[0].v[2][2] = ((n - 2) * (n - 3) / 2 % MOD + n - 3) * ALLinv % MOD;
	G[0].v[2][3] = ALLinv;
	G[0].v[2][4] = ALLinv;
	G[0].v[2][6] = (n - 3) * ALLinv % MOD;
	G[0].v[3][1] = ALLinv;
	G[0].v[3][2] = ALLinv;
	G[0].v[3][3] = ((n - 2) * (n - 3) / 2 % MOD + n - 3) * ALLinv % MOD;
	G[0].v[3][5] = ALLinv;
	G[0].v[3][6] = (n - 3) * ALLinv % MOD;
	G[0].v[4][1] = ALLinv;
	G[0].v[4][2] = ALLinv;
	G[0].v[4][4] = ((n - 2) * (n - 3) / 2 % MOD + n - 3) * ALLinv % MOD;
	G[0].v[4][5] = ALLinv;
	G[0].v[4][6] = (n - 3) * ALLinv % MOD;
	G[0].v[5][0] = ALLinv;
	G[0].v[5][3] = ALLinv;
	G[0].v[5][4] = ALLinv;
	G[0].v[5][5] = ((n - 2) * (n - 3) / 2 % MOD + n - 3) * ALLinv % MOD;
	G[0].v[5][6] = (n - 3) * ALLinv % MOD;
	G[0].v[6][2] = G[0].v[6][3] = G[0].v[6][4] = G[0].v[6][5] = ALLinv;
	G[0].v[6][6] = ((n - 2) * (n - 3) / 2 % MOD + n - 4 + n - 3) * ALLinv % MOD;
	for(int i = 1; i < 32; i++) G[i] = G[i - 1] * G[i - 1];
	memset(tmp.v,0,sizeof(tmp.v));
	for(int i = 0; i < 7; i++) tmp.v[i][i] = 1;
	for(int i = 0; i < 32; i++) if(m >> i & 1LL) tmp = tmp * G[i];
	int ans = 0;
	int inv = qpow(n - 2,MOD - 2);
	int ALLL = 0;
	sort(b + 1,b + n + 1);
	for(int i = 1; i <= n; i++){
		int id = upper_bound(b + 1,b + n + 1,a[i] - y) - b - 1;
		ALL[i] += id;
		id = lower_bound(b + 1,b + n + 1,a[i] + y) - b;
		ALL[i] += n + 1 - id;
		ALL[i] %= MOD;
		(ALLL += ALL[i]) %= MOD; 
//		printf("%lld\n",ALL[i]);
	}
	int invv = qpow((n - 2) * (n - 3) % MOD,MOD - 2);
	int ALLcoef = 0;
	for(int i = 1; i <= n; i++){
		int res = Qr(i);
		int len = min(n,i + x) - i;
		int lft = len - res;
		(ans += (tmp.v[0][0] + tmp.v[0][1]) % MOD * lft % MOD) %= MOD;
		int coef = (ALL[i] % MOD * len % MOD - lft) % MOD;
		(ans += (tmp.v[0][2] + tmp.v[0][4]) % MOD * coef % MOD * inv % MOD) %= MOD;
		(ALLcoef += len % MOD * ALLL % MOD) %= MOD;
		(ALLcoef -= 2 * lft % MOD) %= MOD;
		(ALLcoef -= coef * 2 % MOD) %= MOD;
	}
	for(int i = 1; i <= n; i++){
		int res = Ql(i);
		int len = i - max(1LL,i - x);
		int lft = len - res;
		int coef = (ALL[i] * len % MOD - lft) % MOD;
		(ans += (tmp.v[0][3] + tmp.v[0][5]) % MOD * coef % MOD * inv % MOD) %= MOD;
		(ALLcoef -= coef * 2 % MOD) %= MOD;
	}
	(ALLcoef *= invv) %= MOD;
	(ans += ALLcoef * tmp.v[0][6] % MOD) %= MOD;
	(ans *= qpow(ALlL,m)) %= MOD;
	ans = (ans + MOD) % MOD;
	printf("%lld",ans);
    return 0;
}

```
