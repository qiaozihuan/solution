先手玩一些简单情况，不难发现每次形如走到位于当前位置某侧的最远球再往回走并拿起这部分的球，证明考虑调整法。

不难得出一个 dp：设 $f_{1/2,l,r,0/1}$ 为：从最左侧球或最右侧球开始，当前还未拿起的球区间为 $[l,r]$，当前在该区间左侧或右侧，对应的最小代价。转移是简单的，求解答案只要把绝对值拆一下维护前后缀 min 即可，瓶颈在于 $O(n^2)$ 的 dp。

接下来没有什么优化方法了，不过注意到 $T\le5\times10^5=Z$，也就是说 $f>Z$ 的状态全部是无效的，但是貌似没有什么优化效果。转而考虑答案量级，然而位置全部相同时答案与 $n$ 关系不大。

显然相同位置的球决策相同，考虑对 dp 稍稍修改。将球的位置去重，设位置种数为 $m$ 那么 dp 是 $O(m^2)$ 的。注意到答案至少是 $O(m^2)$ 级别的，故 $m$ 应为 $O(\sqrt Z)$ 级别，超出全部输出 `No` 即可。

那么 dp 就变成 $O(Z)$ 了，可以通过。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define rep(i,l,r) for(int i=(l),qwp=(r);i<=qwp;i++)
#define per(i,r,l) for(int i=(r),qwp=(l);i>=qwp;i--)
#define repll(i,l,r) for(ll i=(l),qwp=(r);i<=qwp;i++)
#define perll(i,r,l) for(ll i=(r),qwp=(l);i>=qwp;i--)
#define pb push_back
#define ins insert
#define clr clear
#define ers(S,X) (S).erase((S).find((X)))
#define uset unordered_set
#define umap unordered_map
#define mset multiset
#define pct __builtin_popcount
using namespace std;
namespace ax_by_c{
typedef unsigned long long ull;
typedef long long ll;
typedef double db;
constexpr ll llinf=3e18;
constexpr int N=4005;
void chk(ll &x,ll y){x=(x<y)?(x):(y);}
int n,m,q,a[N],b[N];
map<int,int>cnt;
ll f1[N][N][2],f2[N][N][2],p1[N],p2[N],s1[N],s2[N];
void slv(int _csid,int _csi){
	scanf("%d%d",&n,&m);rep(i,1,n){int x;scanf("%d",&x),cnt[x]++;}
	if(cnt.size()>4000){
		scanf("%d",&q);
		rep(_,1,q)puts("No");
		return ;
	}
	m=0;for(auto x:cnt)m++,a[m]=x.first,b[m]=x.second+b[m-1];
	rep(i,1,m)rep(j,1,m)f1[i][j][0]=f1[i][j][1]=llinf;f1[1][m][0]=0;
	per(len,m,2)for(int i=1,j=len;j<=m;i++,j++){
		rep(k,0,1)chk(f1[i][j][k^1],f1[i][j][k]+(ll)(n+1-b[j]+b[i-1])*(a[j]-a[i]));
		chk(f1[i+1][j][0],f1[i][j][0]+b[i]-b[i-1]+(ll)(n+1-b[j]+b[i])*(a[i+1]-a[i]));
		chk(f1[i][j-1][1],f1[i][j][1]+b[j]-b[j-1]+(ll)(n+1-b[j-1]+b[i-1])*(a[j]-a[j-1]));
	}
	rep(i,1,m)rep(j,1,m)f2[i][j][0]=f2[i][j][1]=llinf;f2[1][m][1]=0;
	per(len,m,2)for(int i=1,j=len;j<=m;i++,j++){
		rep(k,0,1)chk(f2[i][j][k^1],f2[i][j][k]+(ll)(n+1-b[j]+b[i-1])*(a[j]-a[i]));
		chk(f2[i+1][j][0],f2[i][j][0]+b[i]-b[i-1]+(ll)(n+1-b[j]+b[i])*(a[i+1]-a[i]));
		chk(f2[i][j-1][1],f2[i][j][1]+b[j]-b[j-1]+(ll)(n+1-b[j-1]+b[i-1])*(a[j]-a[j-1]));
	}
	rep(i,1,m)chk(f1[i][i][0],f1[i][i][1]),chk(f2[i][i][0],f2[i][i][1]);
	p1[0]=p2[0]=s1[m+1]=s2[m+1]=llinf;
	rep(i,1,m){
		p1[i]=min(p1[i-1],f1[i][i][0]+b[i]-b[i-1]-(ll)(n+1)*a[i]);
		p2[i]=min(p2[i-1],f2[i][i][0]+b[i]-b[i-1]-(ll)(n+1)*a[i]);
	}
	per(i,m,1){
		s1[i]=min(s1[i+1],f1[i][i][0]+b[i]-b[i-1]+(ll)(n+1)*a[i]);
		s2[i]=min(s2[i+1],f2[i][i][0]+b[i]-b[i-1]+(ll)(n+1)*a[i]);
	}
	scanf("%d",&q);
	rep(_,1,q){
		int s,t,x;bool res=0;
		scanf("%d%d%d",&s,&t,&x);
		int p=lower_bound(a+1,a+1+m,t)-a;
		res|=abs(s-a[1])+p1[p-1]+(ll)(n+1)*t<=x;
		res|=abs(s-a[1])+s1[p]-(ll)(n+1)*t<=x;
		res|=abs(s-a[m])+p2[p-1]+(ll)(n+1)*t<=x;
		res|=abs(s-a[m])+s2[p]-(ll)(n+1)*t<=x;
		puts(res?"Yes":"No");
	}
}
void main(){
	// ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	int T=1,csid=-1;
	// scanf("%d",&csid);
	// scanf("%d",&T);
	// scanf("%d",&csid);
	rep(i,1,T)slv(csid,i);
}
}
int main(){string __name="";if(__name!="")freopen((__name+".in").c_str(),"r",stdin),freopen((__name+".out").c_str(),"w",stdout);ax_by_c::main();return 0;}
/*
g++ -std=c++14 -O2 -Wall -Wextra "-Wl,--stack=200000000" A.cpp -o A.exe
A.exe
*/
```
:::
