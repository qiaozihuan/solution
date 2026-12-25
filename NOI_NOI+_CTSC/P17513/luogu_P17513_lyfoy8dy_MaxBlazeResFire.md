update：之前的复杂度写错了。

建立 $\rm AC$ 自动机，预处理 $27$ 个矩阵 $M_0,M_a,M_b,\cdots,M_z$，分别代表普通追加一个任意字符和追加一个指定字符。

现在我们要求 $v\times M^{l_0}\times M_{s_1}\times M^{l_1}\times\cdots\times M_{s_k}\times M^{l_k}$。$v$ 是初始向量。

你发现，计算向量乘以矩阵并得到向量的复杂度 $O((\sum|s_i|)^2)$ 是对的。套路地，预处理所有 $M^{2^i}$，那么上面那一串就可以拆成 $O(k\log L)$ 个向量乘矩阵的操作。

复杂度 $O\big(((\sum|s_i|)^3+K(\sum|s_i|)^2)\log L\big)$。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;

typedef long long ll;
#define MAXS 105
#define mod 998244353

ll L;
int K,N,nxt[MAXS][26],fail[MAXS],nodecnt,edp[MAXS],dang[MAXS];
char s[MAXS];

inline void chkadd( int &x , int k ){ x += k; if( x >= mod ) x -= mod; }

inline void insert( char *s , int id ){
	int len = strlen( s + 1 ),now = 0;
	for( int i = 1 ; i <= len ; i ++ ){
		int ch = s[i] - 'a';
		if( !nxt[now][ch] ) nxt[now][ch] = ++nodecnt;
		now = nxt[now][ch];
	}
	edp[now] = 1;
}

inline void build(){
	queue<int> Q;
	for( int i = 0 ; i < 26 ; i ++ ) if( nxt[0][i] ) Q.push( nxt[0][i] );
	while( !Q.empty() ){
		int u = Q.front(); Q.pop();
		for( int j = 0 ; j < 26 ; j ++ )
			if( nxt[u][j] ) fail[nxt[u][j]] = nxt[fail[u]][j],Q.push( nxt[u][j] );
			else nxt[u][j] = nxt[fail[u]][j];
	}
	for( int i = 0 ; i <= nodecnt ; i ++ ){
		int now = i;
		while( now ) dang[i] |= edp[now],now = fail[now];
	}
}

struct matrix{
	int a[MAXS][MAXS];
	matrix(){ memset( a , 0 , sizeof( a ) ); }
	inline int* operator []( int x ){ return a[x]; }
	inline matrix operator *( matrix B ){
		matrix C;
		for( int i = 0 ; i <= nodecnt ; i ++ )
			for( int j = 0 ; j <= nodecnt ; j ++ )
				for( int k = 0 ; k <= nodecnt ; k ++ )
					chkadd( C[i][j] , 1ll * a[i][k] * B[k][j] % mod );
		return C;
	}
}M[27],R[61];

inline vector<int> operator *( vector<int> A , matrix X ){
	vector<int> B( nodecnt + 1 );
	for( int i = 0 ; i <= nodecnt ; i ++ )
		for( int j = 0 ; j <= nodecnt ; j ++ )
			chkadd( B[i] , 1ll * A[j] * X[j][i] % mod );
	return B;
}

vector< pair<ll,int> > g;

signed main(){
	scanf("%lld%d%d",&L,&K,&N);
	for( int i = 1 ; i <= K ; i ++ ){
		ll p; char s[4];
		scanf("%lld%s",&p,s + 1);
		g.emplace_back( make_pair( p , s[1] - 'a' ) );
	}
	sort( g.begin() , g.end() );
	for( int i = 1 ; i <= N ; i ++ ) scanf("%s",s + 1),insert( s , i );
	build();
	for( int i = 0 ; i <= nodecnt ; i ++ ){
		for( int ch = 0 ; ch < 26 ; ch ++ ){
			if( dang[nxt[i][ch]] ) continue;
			M[0][i][nxt[i][ch]] ++;
			M[ch + 1][i][nxt[i][ch]] ++;
		}
	}
	R[0] = M[0];
	for( int i = 1 ; i <= 60 ; i ++ ) R[i] = R[i - 1] * R[i - 1];
	ll now = 0;
	vector<int> P( nodecnt + 1 ); P[0] = 1;
	for( pair<ll,int> r : g ){
		ll po = r.first - now - 1;
		for( int i = 60 ; i >= 0 ; i -- ){
			if( po >= ( 1ll << i ) ){
				P = P * R[i];
				po -= 1ll << i;
			}
		}
		P = P * M[r.second + 1];
		now = r.first;
	}
	if( now < L ){
		ll po = L - now;
		for( int i = 60 ; i >= 0 ; i -- ){
			if( po >= ( 1ll << i ) ){
				P = P * R[i];
				po -= 1ll << i;
			}
		}
	}
	int ans = 0;
	for( int i = 0 ; i <= nodecnt ; i ++ ) chkadd( ans , P[i] );
	printf("%d\n",ans);
	return 0;
}
```
::::
