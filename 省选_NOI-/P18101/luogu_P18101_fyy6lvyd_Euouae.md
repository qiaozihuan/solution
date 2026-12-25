本题最猎解。

我们发现，对于每一个查询，我们关注的只是颜色 $i$ 在操作 $l \sim r$ 这个期间内是否存在。

根据题意，颜色 $i$ 会覆盖掉前面的颜色，所以 $i$ 是否存在与前面的颜色其实无关，只和 $i+1 \sim r$ 有关，我们记 $C_i$ 表示颜色 $i$ 存在的最晚时间，那么它存在的条件为 $C_i \le r$。

那么我们如何求出 $C_i$ 呢。

我们令 $P$ 为 $i+1 \sim r$ 并且 $op_i$ 为 $0$ 的 $x_i$ 的最大值，$Q$ 为 $i+1 \sim r$ 并且 $op_i$ 为 $1$ 的 $x_i$ 最小值，因此，若 $op_i$ 为 $0$ 颜色 $i$ 被覆盖条件为 $P \ge x_i$ 或者 $P+1 \ge Q$，$op_i$ 为 $1$ 颜色 $i$ 被覆盖的条件为 $Q \le x_i$ 或者 $P+1 \ge Q$。

而两种 $op$ 的两种被覆盖的事件发生时间的最小值就是 $C_i$。

$D_i$ 表示 $i$ 以后满足 $P+1 \ge Q$ 的最早 $r$。

这个用双指针很好实现，丢到 multiset 里我也是够猎奇了。

然后就把自己加到自己会被删除时间的表里，最后在线性扫一遍用树状数组维护一下，就做完了，按理来说复杂度是 $O((m+q)\log m)$，但是常数巨大，轻松拿下最劣解，这波贪了。

:::info[参考代码]
```cpp
#include<bits/stdc++.h>
using namespace std;



const int N=5e5+5;
const int Inf=1e9+7;

int n,m,q;
int tree[N];



struct T{
	int l;
	int r;
	int dat;
}t[2][N*4];

void pushup(int p,int id){
	t[id][p].dat = min( t[id][p*2].dat , t[id][p*2+1].dat );
}

void build(int p,int l,int r,int id){
	
	t[id][p].l = l; t[id][p].r = r;
	if( l == r ){
		t[id][p].dat = Inf;
		return ;
	}
	
	int mid = ( l + r )/2;
	build(p*2,l,mid,id);
	build(p*2+1,mid+1,r,id);
	pushup(p,id);
}

void upd(int p,int x,int k,int id){
	
	if( t[id][p].l == t[id][p].r ){
		t[id][p].dat = k;
		return ;
	}
	
	int mid = ( t[id][p].l + t[id][p].r )/2;
	if( x <= mid ) upd(p*2,x,k,id);
	else upd(p*2+1,x,k,id);
	pushup(p,id);
}

int qry(int p,int l,int r,int id){
	
	if( t[id][p].l >= l && t[id][p].r <= r )
		return t[id][p].dat;

	int res = Inf;
	int mid = ( t[id][p].l + t[id][p].r )/2;
	
	if( l <= mid ) res = min( res , qry(p*2,l,r,id) );
	if( r > mid ) res = min( res , qry(p*2+1,l,r,id) );
	return res;
}

int lb(int x){
	return x&(-x);
}

void add(int x,int k){
	for(int i=x;i<=m;i+=lb(i))
		tree[i] += k;
}

int Qsum(int x){
	int res = 0;
	for(int i=x;i>0;i-=lb(i))
		res = res + tree[i];
	return res;
}

vector<int> ls;
int op[N],x[N];
int f[N];

multiset<int> S0,S1;

bool check(){
	
	int p = ( S0.empty() ? 0 : *S0.rbegin() );
	int q = ( S1.empty() ? n+1 : *S1.begin() );
	
	return ( p + 1 >= q ? 1 : 0 );
	
}

void Rem(int pos){
	if( op[pos] == 0 ){
		auto it = S0.find( x[pos] );
		S0.erase( it );
	}
	else{
		auto it = S1.find( x[pos] );
		S1.erase( it );
	}
}

void Add(int pos){
	if( op[pos] == 0 ) S0.insert( x[pos] );
	else S1.insert( x[pos] );
}

int nxt0[N],nxt1[N],C[N];

struct Q{
	int l;
	int id;
};
vector<Q> qs[N];

int ans[N];

vector<int> del[N];

int read(){
	int f = 1,k = 0;char c = getchar();
	for(;!isdigit(c);c=getchar())  f = ( c == '-' ? -1 : 1 );
	for(;isdigit(c);c=getchar()) k = k * 10 + c - '0';
	return f * k;
}

void out(int x){
	if( x < 0 ) putchar('-');
	if( x < 10 ) putchar( x + '0' );
	else out( x / 10 ),putchar( (x % 10) + '0' );
	
}

int main(){
	//ios::sync_with_stdio(false);
	//cin.tie(0);

	n = read();
	m = read();
	q = read();
	
	for(int i=1;i<=m;i++){
		op[i] = read();
		x[i] = read();
		ls.push_back(x[i]);
	}
	
	sort(ls.begin(),ls.end());
	ls.erase(unique(ls.begin(),ls.end()),ls.end());
	
	int K = ls.size();

	
	int R = 0;
	for(int L=1;L<=m;L++){
		if( L > 1 && L - 1 <= R ) Rem(L-1);
		if( R < L - 1 ) R = L - 1;
		
		while( R < m && !check() ){
			R++;
			Add( R );
		}
		
		if( check() ) f[L] = R;
		else f[L] = Inf;
	}
	
	for(int i=1;i<=m;i++)
		x[i] = lower_bound(ls.begin(),ls.end(),x[i]) - ls.begin() + 1;
	
	build(1,1,K,0);
	build(1,1,K,1);
	
	for(int i=m;i>=1;i--){
		int pos = x[i];
		if( op[i] == 0 ){
			nxt0[i] = qry(1,pos,K,0);
			upd(1,pos,i,0); 
		}
		
		else{
			nxt1[i] = qry(1,1,pos,1);
			upd(1,pos,i,1);
		}
		
		//cout<<nxt0[i]<<' '<<nxt1[i]<<'\n';
		
	}
	
	for(int i=1;i<=m;i++){
		
		int nxt = ( op[i] == 0 ? nxt0[i] : nxt1[i] );
		
		
		int d = ( i + 1 <= m ? f[i+1] : Inf );
		C[i] = min( nxt , d );
		//cout<<nxt<<' '<<d<<'\n';
	}
	
	for(int i=1;i<=q;i++){
		
		int l,r;
		l = read();
		r = read();
		qs[r].push_back({l,i});
		
	}
	
	for(int i=1;i<=m;i++){
		if( C[i] <= m )
			del[C[i]].push_back(i);
	}
	
	for(int r=1;r<=m;r++){
		
		add(r,1);
		for(int x:del[r]) add(x,-1);
		
		for(auto t:qs[r]){
			int l = t.l;
			int id = t.id;
			ans[id] = Qsum(r) - Qsum(l-1);
			//cout<<id<<' '<<ans[id]<<'\n';
			
		}
	}
	
	for(int i=1;i<=q;i++)
		out(ans[i]),putchar('\n');

	return 0;
}
```
:::
