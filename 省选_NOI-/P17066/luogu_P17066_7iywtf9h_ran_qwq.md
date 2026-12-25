一个不用线段树和树状数组的做法。

考虑保证连通这个性质有什么用。发现至少有一条竖边，且把竖边拿出来把图分成很多段，首段和末段横边都是满的，中间段可能横边是满的可能缺一条。

因此桥有几种：

1. 首段和末段的横边都是桥；
2. 缺一条横边的中间段的所有横边都是桥；
3. 左边区间或者右边区间是首段、尾段或者横边不满的竖边是桥。

拿 set 维护所有竖边的信息，每条竖边记录位置和右边区间缺的那条边（如果不缺记为 $0$）。

删除或加入一条横边或竖边对 set 的影响是 $O(1)$ 的，因此可以直接把答案的变化求出来。

:::info[代码，写起来很史。]
```cpp
#include<bits/stdc++.h>
#define il inline
#define ui unsigned int
#define ll long long
#define ull unsigned ll
#define lll __int128
#define db double
#define ldb long double
#define pii pair<int,int>
#define vi vector<int>
#define vpii vector<pii>
#define fir first
#define sec second
#define gc getchar
#define pc putchar
#define pb push_back
#define lb lower_bound
#define ub upper_bound
#define pct __builtin_popcount
#define mst(a,x) memset(a,x,sizeof a)
#define mcp(a,b) memcpy(a,b,sizeof b)
using namespace std;
const int N=2e5+10,INF=0x3f3f3f3f,MOD=998244353;
const ll INFll=0x3f3f3f3f3f3f3f3f;
il int rd() {int x=0,f=1; char ch=gc(); while(ch<'0'||ch>'9') {if(ch=='-') f=-1; ch=gc();} while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc(); return x*f;}
il ll rdll() {ll x=0; int f=1; char ch=gc(); while(ch<'0'||ch>'9') {if(ch=='-') f=-1; ch=gc();} while(ch>='0'&&ch<='9') x=x*10+ch-'0',ch=gc(); return x*f;}
il void wr(int x) {if(x==INT_MIN) return printf("-2147483648"),void(); if(x<0) return pc('-'),wr(-x); if(x<10) return pc(x+'0'),void(); wr(x/10),pc(x%10+'0');}
il void wrll(ll x) {if(x==LLONG_MIN) return printf("-9223372036854775808"),void(); if(x<0) return pc('-'),wrll(-x); if(x<10) return pc(x+'0'),void(); wrll(x/10),pc(x%10+'0');}
il void wr(int x,const char *s) {wr(x),printf("%s",s);}
il void wrll(ll x,const char *s) {wrll(x),printf("%s",s);}
il int vmod(int x) {return x>=MOD?x-MOD:x;}
il int vadd(int x,int y) {return vmod(x+y);}
il int vsub(int x,int y) {return vmod(x-y+MOD);}
il int vmul(int x,int y) {return 1ll*x*y%MOD;}
il int qpow(int x,int y) {int r=1; for(;y;y>>=1,x=vmul(x,x)) if(y&1) r=vmul(r,x); return r;}
il void cadd(int &x,int y) {x=vmod(x+y);}
il void csub(int &x,int y) {x=vmod(x-y+MOD);}
il void cmul(int &x,int y) {x=vmul(x,y);}
il void cmax(int &x,int y) {x<y&&(x=y);}
il void cmaxll(ll &x,ll y) {x<y&&(x=y);}
il void cmin(int &x,int y) {x>y&&(x=y);}
il void cminll(ll &x,ll y) {x>y&&(x=y);}
int n,m,as;
set<pii> st;
void QwQ() {
	n=rd(),m=rd(),as=0,st.clear();
	for(int i=1;i<=n;i++) st.insert({i,0});
	for(int fg,o,x,p,y;m--;) {
		fg=rd(),o=rd(),x=rd(),p=rd(),y=rd();
		if(x==y) {
			if(fg==1) {
				if(st.begin()->sec) as--;
				if(st.size()==1||prev(prev(st.end()))->sec) as--;
				auto it=st.lb({x,-INF});
				if(it!=st.begin()&&prev(it)!=st.begin()&&prev(prev(it))->sec&&prev(it)->sec) as--;
				if(it!=st.begin()&&prev(it)->sec&&it->sec) as--;
				if(it==st.end()) as-=(x-prev(it)->fir)*2,st.insert({x,0});
				else if(it==st.begin()) as-=(it->fir-x)*2,st.insert({x,0});
				else {
					int a=prev(it)->fir,b=prev(it)->sec;
					if(!b) st.insert({x,0});
					else if(b>0) {
						if(b<x) as-=(it->fir-x)*2,st.insert({x,0});
						else as-=(x-a)*2,st.erase(prev(it)),st.insert({a,0}),st.insert({x,b});
					} else {
						b=-b;
						if(b<x) as-=(it->fir-x)*2,st.insert({x,0});
						else as-=(x-a)*2,st.erase(prev(it)),st.insert({a,0}),st.insert({x,-b});
					}
				}
				it=st.lb({x,-INF});
				if(it!=st.begin()&&prev(it)!=st.begin()&&prev(prev(it))->sec&&prev(it)->sec) as++;
				if(it!=st.begin()&&prev(it)->sec&&it->sec) as++;
				if(next(it)!=st.end()&&it->sec&&next(it)->sec) as++;
				if(st.begin()->sec) as++;
				if(st.size()==1||prev(prev(st.end()))->sec) as++;
			} else {
				if(st.begin()->sec) as--;
				if(st.size()==1||prev(prev(st.end()))->sec) as--;
				auto it=st.lb({x,-INF});
				if(it!=st.begin()&&prev(it)!=st.begin()&&prev(prev(it))->sec&&prev(it)->sec) as--;
				if(it!=st.begin()&&prev(it)->sec&&it->sec) as--;
				if(next(it)!=st.end()&&it->sec&&next(it)->sec) as--;
				int c=it->sec;
				if(it==st.begin()) as+=(next(it)->fir-x)*2,st.erase({x,0});
				else if(it==prev(st.end())) as+=(x-prev(it)->fir)*2,st.erase({x,0});
				else {
					int a=prev(it)->fir,b=prev(it)->sec;
					if(b&&c) assert(0);
					if(c) as+=(x-a)*2,st.erase(prev(it)),st.erase(it),st.insert({a,c});
					else {
						if(b) as+=(next(it)->fir-x)*2;
						st.erase(it);
					}
				}
				it=st.lb({x,-INF});
				if(it!=st.begin()&&prev(it)!=st.begin()&&prev(prev(it))->sec&&prev(it)->sec) as++;
				if(it!=st.begin()&&prev(it)->sec&&it->sec) as++;
				if(st.begin()->sec) as++;
				if(st.size()==1||prev(prev(st.end()))->sec) as++;
			}
		} else if(!o) {
			if(x>y) swap(x,y);
			auto it=prev(st.lb({y,-INF}));
			assert(it!=prev(st.begin()));
			if(st.begin()->sec) as--;
			if(st.size()==1||prev(prev(st.end()))->sec) as--;
			if(it!=st.begin()&&it->sec&&prev(it)->sec) as--;
			if(it->sec&&next(it)->sec) as--;
			if(fg==1) {
				int a=it->fir;
				as-=(next(it)->fir-a)*2-1;
				st.erase(it),st.insert({a,0});
			} else {
				int a=it->fir;
				as+=(next(it)->fir-a)*2-1;
				st.erase(it),st.insert({a,x});
			}
			it=prev(st.lb({y,-INF}));
			if(it!=st.begin()&&it->sec&&prev(it)->sec) as++;
			if(it->sec&&next(it)->sec) as++;
			if(st.begin()->sec) as++;
			if(st.size()==1||prev(prev(st.end()))->sec) as++;
		} else {
			if(x>y) swap(x,y);
			auto it=prev(st.lb({y,-INF}));
			assert(it!=prev(st.begin()));
			if(st.begin()->sec) as--;
			if(st.size()==1||prev(prev(st.end()))->sec) as--;
			if(it!=st.begin()&&it->sec&&prev(it)->sec) as--;
			if(it->sec&&next(it)->sec) as--;
			if(fg==1) {
				int a=it->fir;
				as-=(next(it)->fir-a)*2-1;
				st.erase(it),st.insert({a,0});
			} else {
				int a=it->fir;
				as+=(next(it)->fir-a)*2-1;
				st.erase(it),st.insert({a,-x});
			}
			it=prev(st.lb({y,-INF}));
			if(it!=st.begin()&&it->sec&&prev(it)->sec) as++;
			if(it->sec&&next(it)->sec) as++;
			if(st.begin()->sec) as++;
			if(st.size()==1||prev(prev(st.end()))->sec) as++;
		}
		wr(as,"\n");
//		for(auto [x,y]:st) wr(x," "),wr(y," "); puts("");
	}
}
signed main() {
//	freopen("in.in","r",stdin),freopen("out.out","w",stdout);
	int T=rd(); while(T--) QwQ();
}
```
