# solution

赛时最后两分钟极限调出来，但死在了空间上。。。含泪 80pts。~~大哭~~

设 $p_i=A_i-A_{i-1}$，$p_i\in\{-1,1\}$，会发现对于修改操作就是将这段区间的 $p_i$ 取反。

样例提示还挺明显的。会发现 $k>1$ 时答案一定为 $2$，然后 $k=0$ 时答案为 $1$，接下来主要考虑 $k=1$ 时的答案。

考虑一段区间的答案。发现每一步都只能走到这个位置往上或往下一个的位置，设 $x_i$ 表示往上时的答案，$y_i$ 表示往下时的答案。那么转移根据这个点的 $p_i$ 来决定，是比较容易的。

由于有区间修改，可以用线段树维护。那么需要处理如何合并两个区间。

对于一个区间开头的上下位置的 $x,y$ 是未知的，直接看作两个未知数带入答案，并维护区间末尾的对应的未知数的表达式，和区间开头的 $p_i$ 用于转移。

因此每一次合并只需要将前一段区间的未知数表达式带到后一段的就行了。

区间修改会使 $p_i$ 取反，不难发现只用将对应的未知数换一下就可以了。

注意 $n$ 很大，用动态开点线段树维护，时空复杂度 $\mathcal{O}(m \log n)$。注意不要开太多 long long，会 MLE 的。

# Code

```cpp line-numbers
#include<bits/stdc++.h>
#define IOS cin.tie(0),cout.tie(0),ios::sync_with_stdio(0)
#define ll long long
#define db double
#define pb push_back
#define eb emplace_back
#define MS(x,y) memset(x,y,sizeof(x))
#define MC(x,y) memcpy(x,y,sizeof(x))
#define PLL pair<ll,ll>
#define PII pair<int,int>
//#define Tp template<typename T>
//#define Ts template<typename T,typename ...args>
#define lb(x) ((x)&(-x))
using namespace std;
const int N=2e5+20,M=1e5+20;
const ll INF=1ll<<60,mod=19990721;
namespace H_H{
	inline ll add(ll x){
		return x-mod*(x>=mod);
	}
	inline ll del(ll x){
		return x+mod*(x<0);
	}
	struct node{
		int a,b;
		node(){a=b=0;}
		node(ll _a,ll _b){a=_a%mod,b=_b%mod;}
		inline node operator + (const node &xx) const{
			return node(add(a+xx.a),add(b+xx.b));
		}
		inline node operator * (const ll &xx) const{
			return node(1ll*a*xx%mod,1ll*b*xx%mod);
		}
		inline node cov(node xx,node yy){
			return xx*a+yy*b;
		}
	};
	struct point{
		int val;
		node x,y;
		point(){x=node(0,0);y=node(0,0);}
		point(int _val,node _x,node _y){
			val=_val;x=_x,y=_y;
		}
		inline point operator * (point &xx) const{
			node tx,ty;
			if(xx.val){
				tx=node(add(x.a+x.b),x.b);
				ty=node(add(y.a+y.b),y.b);
			}
			else{
				tx=node(x.a,add(x.a+x.b));
				ty=node(y.a,add(y.a+y.b));
			}
			return point(val,tx.cov(xx.x,xx.y),ty.cov(xx.x,xx.y));
		}
	};
	point pre[N*60];
	struct Tree{
		int ls,rs;
		int rev;//0:-1,1:1
		inline void tag(int p){
			rev^=1;pre[p].val^=1;
			swap(pre[p].x.a,pre[p].y.b);
			swap(pre[p].x.b,pre[p].y.a);
		}
		#define ls(p) t[p].ls
		#define rs(p) t[p].rs
		#define val(p) pre[p].val
		#define rev(p) t[p].rev
	}t[N*60];
	int cnt;
	inline point ero(ll len){
		return point(1,node(1,0),node((len-1)%mod,1));
	}
	inline void newnode(int p,ll len){
		val(p)=1;
		pre[p]=ero(len);
	}
	inline void up(int p,ll L,ll R){
		val(p)=(!ls(p))?1:val(ls(p));
		ll mid=(L+R)>>1;
		point ls=(!ls(p))?ero(mid-L+1):pre[ls(p)];
		point rs=(!rs(p))?ero(R-mid):pre[rs(p)];
		pre[p]=ls*rs;
	}
	inline void down(int p,ll L,ll R){
		if(rev(p)){
			ll mid=(L+R)>>1;
			if(!ls(p)) ls(p)=++cnt,newnode(ls(p),mid-L+1);
			if(!rs(p)) rs(p)=++cnt,newnode(rs(p),R-mid);
			t[ls(p)].tag(ls(p));
			t[rs(p)].tag(rs(p));
			rev(p)=0;
		}
	}
	inline void update(int &p,ll L,ll R,ll l,ll r){
		if(!p) p=++cnt,newnode(p,R-L+1);
		if(l<=L && R<=r) return t[p].tag(p);
		down(p,L,R);
		ll mid=(L+R)>>1;
		if(l<=mid) update(ls(p),L,mid,l,r);
		if(mid<r) update(rs(p),mid+1,R,l,r);
		up(p,L,R);
	}
	inline point query(int p,ll L,ll R,ll l,ll r,int rev){
		if(!p){
			point tp=ero(min(R,r)-max(L,l)+1);
			if(rev){
				tp.val^=1;
				swap(tp.x.a,tp.y.b);
				swap(tp.x.b,tp.y.a);
			}
			return tp;
		}
		if(l<=L && R<=r){
			point tp=pre[p];
			if(rev){
				tp.val^=1;
				swap(tp.x.a,tp.y.b);
				swap(tp.x.b,tp.y.a);
			}
			return tp;			
		}
		rev^=rev(p);
		ll mid=(L+R)>>1;
		if(mid<l) return query(rs(p),mid+1,R,l,r,rev);
		if(r<=mid) return query(ls(p),L,mid,l,r,rev);
		point rr=query(rs(p),mid+1,R,l,r,rev);
		return query(ls(p),L,mid,l,r,rev)*rr;
	}
	int rt,m;ll n;
	int main(){
		cin>>n>>m;
		ll lastans=0;
		for(int i=1,o;i<=m;i++){
			cin>>o;
			if(!o){
				ll l,r;cin>>l>>r;
				l=(l+lastans)%n+2;
				r=(r+lastans)%n+2;
				update(rt,1,n,l,r);
			}
			else{
				ll l,r,k;cin>>l>>r>>k;
				l=(l+lastans)%n+1;
				r=(r+lastans)%n+1;
				if(!k){
					cout<<(lastans=1)<<"\n";
					continue;
				}
				if(k!=1){
					cout<<(lastans=2)<<"\n";
					continue;
				}
				point tp=query(rt,1,n,l,r,0);
				lastans=tp.x.a+tp.x.b+tp.y.a+tp.y.b;
				lastans%=mod;
				cout<<lastans<<"\n";
			}
		}
		return 0;
	}
}
int main(){	
	freopen("1.in","r",stdin);
	freopen("1.out","w",stdout);
	IOS;H_H::main();
	return 0;
}
```
