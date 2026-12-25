省流：$O(\sum k\times \log(n))$ 做法。

考虑操作分块。

发现 $1$ 操作中 $y$ 是非负的，也就是每个前缀的众数要么不变，要么变成 $b_x$。

考虑设立阀值 $B$，若上一次重构后被一操作影响到的下标（下称关键点）大于 $B$ 则直接线性重构。

考虑零散操作。

开一个桶维护每个数的出现次数，开线段数维护关键点 $b$ 的出现次数，每次询问时从后往前扫，线段树单点修改全局最大值即可。

块长我取了 $600$，能 800ms 稳定通过。

代码：
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int T;
#define ll long long
// #define getchar() (xS == xTT && (xTT = (xS = xB) + fread(xB , 1 , 1 << 23 , stdin) ,xS == xTT) ? 0 : *xS++)
// #define putchar(x) (p3 - obuf < 1000000) ? (*p3++ = x) : (fwrite(obuf , p3 - obuf , 1 , stdout) , p3 = obuf , *p3++ = x)
char xch,xB[1<<23],*xS=xB,*xTT=xB,obuf[1000000],*p3=obuf;
inline ll read(){
    char op = getchar();
    ll x = 0, f = 1;
    while(op < '0' || op > '9'){
        f = (op == '-' ? -1 : 1);
        op = getchar();
    }
    while (op >= '0' && op <= '9') {
        x = (x << 1) + (x << 3) + (op ^ 48);
        op = getchar();
    }
    return x * f;
}
static char cc[20];
template <class T>
inline void pt(T x){
    int len = 0;
    if(!x) return putchar('0') , void();
    if(x < 0){
        x = -x;
		putchar('-');
	}
    while(x){
        cc[len++] = x % 10 + '0';
		x /= 10;
	}
    while(len--) putchar(cc[len]);
}
namespace bl{
	int a[1000005]  , b[1000005] , n , m  , op , xx , yy;
	int cnt[2005][2005];

	pair<int,int> f[1000005];
	inline void add(int x , int y , int op = 1){
		if(op) a[x] += y;
		for(int i = x;i <= n ; i  ++ )  {
			cnt[i][b[x]] += y;
			if(f[i].second < cnt[i][b[x]]){
				f[i].first = b[x];
				f[i].second = cnt[i][b[x]];
			}
			else if(f[i].second == cnt[i][b[x]] && f[i].first < b[x]){
				f[i].first = b[x];
				f[i].second = cnt[i][b[x]];
			}
		}
	}
	inline int query(int q){
		int now = 0;
		for(int k = 1 , i = n;k <= n;k++ , i--){
			now ^= (a[i] * f[i].first);
			if(now == q) return k;
		}
		return -1;
	}
	signed main(){
		n = read(),  m = read();
		for(int i = 1;i <= n ; i  ++ ) a[i] = read() , b[i] = read() , f[i].first = f[i].second = INT_MIN;
		for(int i = 1;i <= n ; i  ++ ) add(i , a[i] , 0);
			// for(int i = 1;i <= n ; i ++ )cout<<a[i] <<' '<< f[i].first<<'\n';
			// 	cout<<'\n';
			// return 0;
		while(m--){
			op = read() , xx = read();
			if(op  == 1){
				yy=read();
				add(xx , yy);
			}
			else{
				cout<<query(xx)<<'\n';
			}
			// for(int i = 1;i <= n ; i ++ )cout<<a[i] * f[i].first<<' ';
			// 	cout<<'\n';
			// return 0;
		}
		return 0;
	}
};
const int N = 3e5 + 5;
namespace no_op_2{
	int cc[N];
	int n , m , a[N] , b[N] , c[N] , f[N];
	unordered_map<int,int> qq;
	signed main(){
		n = read(),  m = read();
		for(int i = 1;i <=  n ; i ++) a[i] = read() , b[i] = read() ;
			int id = 0;
		for(int i = 1;i <= n; i  ++ ) {
			c[b[i]] += a[i];
			if(!id){
				id = b[i];
			}
			else{
				if(c[id] < c[b[i]] || (c[id] == c[b[i]] && id < b[i])){
					id = b[i];
				}
			}
			f[i] = id;
			// cout<<f[i]<<' ';
		}
// cout<<'\n';
		c[n + 1] = 0;
		for(int i = n;i;i--){
			c[i] = c[i + 1] ^ (f[i] * a[i]);
			qq[c[i]]=max(qq[c[i]] , i);
		}
		int op , x;
		while(m--){
			op = read() , x = read();
			cout<<n - qq[x] + 1<<'\n';
		}
		return 0;
	}
}
namespace b1{
	int n , m , a[1000005] , b[1000005];
	signed main(){
		n = read(),  m = read();
		int now = 0 ;
		for(int i = 1;i <= n  ; i ++ ) a[i] = read() , b[i] = read() , now ^= a [ i  ];
		int op , x , y;
		while(m--){
			op = read() , x = read();
			if(op == 1){
				y = read();
				now ^= a[x];
				a[x] += y;
				now ^= a[x];
			}
			else{
				int nn = 0;
				bool fg = 0;
				for(int i = n , j = 1;i; i -- , j++){
					nn ^= a[i];
					if(nn == x){
						pt(j);
						fg = 1;
						putchar('\n');
						break;
					}
				}
				if(!fg){
					exit(0);
				}
			}
		}
		fwrite(obuf , p3 - obuf , 1 , stdout);
		return 0;
	}
}
namespace zj{
	int cc[N];
	int n , m , xx , a[N] , b[N] , c[N] , f[N];
	unordered_map<int,int> qq;
	int s[N] , tp , ct[N] , ii[N];
	struct node{
		int x,id;
		bool operator <(const node &c) const{
			if(!id) return 1;
			if(!c.id) return 0;
			if(x ^ c.x) return x < c.x;
			return id < c.id;
		}
		bool operator >(const node &c) const{
			if(!id) return 0;
			if(!c.id) return 1;
			if(x ^ c.x) return x > c.x;
			return id > c.id;
		}
	};
	node d[N<<2];
	#define ls (p<<1)
	#define rs (p<<1|1)
	inline void pushup(int p){d[p]=max(d[ls],d[rs]);}
	inline void build(int p , int l , int r){
		if(l == r){
			// cerr<<"can "<<p<<' '<<s[l]<<' '<<ct[s[l]]<<'\n';
			d[p].x = ct[s[l]];
			d[p].id = s[l];
			return ;
		}
		int mid = l + r >> 1;
		build(ls , l , mid) , build(rs , mid + 1 , r);
		pushup(p);
	}
	inline void upd(int p , int id , int l , int r , int v){
		if(l == r){
			// cout<<"jyq "<<p<<' '<<d[p].x<<' ';
			d[p].x -= v;
			// cout<<d[p].x<<'\n';
			return ;
		}
		int mid = l + r >> 1;
		if(id <= mid) upd(ls , id , l , mid , v);
		else upd(rs , id , mid + 1 , r , v) ;
		pushup(p);
	}
	#undef ls
	#undef rs
	inline void rebuild(int op = 1){
		for(int i = 1;i <= tp;i++){
			ii[s[i]] = 0;
		}
		tp = 0;
		int id = 0;
		for(int i = 1;i <= n; i  ++ ) c[b[i]] = 0;
			int cnt = 0;
		for(int i = 1;i <= n; i  ++ ) {
			c[b[i]] += a[i];
			if(!id){
				id = b[i];
			}
			else{
				if(c[id] < c[b[i]] || (c[id] == c[b[i]] && id < b[i])){
					id = b[i];
				}
			}
			f[i] = id;
			// cout<<f[i]<<' ';
		}
	}
	int B = 600 , nnow;
	inline int query(int q){
		// cout<<"adas "<<ct[3]<<'\n';
		int now = 0;
		node tmp;
		if(tp >= 1)
		build(1 , 1 , tp);
		else d[1].id = d[1].x = tmp.x = tmp.id = 0;
		for(int k = 1 , i = n;k <= n;k++ , i--){
			tmp.x = ct[f[i]];
			tmp.id = f[i];
			now ^= (a[i] * max(tmp , d[1]).id);
			// cerr<<i<<' '<<f[i]<<' ' <<d[1].id<<' '<<tmp.x<<' '<<d[1].x<<' '<<max(tmp , d[1]).id<<' '<<' '<<' ';
			// cerr<<i<<' '<<a[i]<<' '<<b[i]<<' '<<ii[b[i]]<<' '<<f[i]<<' '<<(d[1].id)<<' '<<d[1].x<<' '<<' ';
			if(ii[b[i]]){
				upd(1 , ii[b[i]] , 1 , tp , a[i]);
			}
			ct[b[i]] -= a[i];
			if(now == q){
				// cout<<'\n';
				for(int j = i;j <= n;j++) ct[b[j]] += a[j];
				return k;
			}
		}
				for(int j = 1;j <= n;j++) ct[b[j]] += a[j];
		return -1;
	}
	signed main(){
		n = read(),  m = read();
		xx = sqrt(n);
		int ccc = 0;
		for(int i = 1;i <=  n ; i ++) a[i] = read() , b[i] = read() , ct[b[i]] += a[i];
			int id = 0 , op , x , y;
		rebuild(0);
		bool fg = 0;
		while(m--){
			op=read(),x=read();
			if(op == 1){
				nnow++;
				y=read();
				a[x]  += y;
				ct[b[x]] += y;
				if(!ii[b[x]]){
					s[++tp] = b[x];
					ii[b[x]] = tp;
				}
			}			
			else{
				pt(query(x));
				putchar('\n');
			}
			// cerr<<"dw "<<tp<<'\n';
			if(tp >= B){
				// cerr<<"OK\n";
				rebuild();
			}
		}
		fwrite(obuf , p3 - obuf , 1 , stdout);
		return 0;
	}
}
signed main(){
	T = read();
	// if(T <= 7) return zj::main();
	// if(T <= 9) return no_op_2::main();
	// if(T <= 10) return b1::main();
	return zj::main();
}
```
