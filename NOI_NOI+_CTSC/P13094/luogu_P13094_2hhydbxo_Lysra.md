### [P13094 [FJCPC 2025] 帕累托前沿](https://www.luogu.com.cn/problem/P13094)

**标签：扫描线，cdq，线段树，二分**

### Solution

毫无新意扫描线题。

预处理出每个点往左往右最长可拓展到的位置 $l_i,r_i$。

然后问题就会转化为问多少 $i$ 满足：$l_i\le L\le i\le R\le r_i$。

这个是静态矩形加单点查，离线下来做 BIT 扫描线就做完了。

至于预处理，我们要处理这样一个东西：

- $a_j\ge a_i$

- $b_j\ge b_i$

- $j<i$

$l_i$ 就是满足要求的 $j_{\max}$，$r_i$ 同理。

一开始直接暴力 cdq 的，时间复杂度 $O(n\log^2n)$ 的，卡了好久常才过。

事后看题解才发现降智了，这种三维偏序求的是 $j_{\max}$ 所以可以用线段树上二分优化到 $O(n\log n)$。

具体来讲，考虑按 $a_i$ 降序排序，将 $b_i$ 插入线段树 $i$ 的位置，每次对线段树区间的 $\max$ 二分即可。

代码还是双 $\log$ 的，线段树那个懒得写了（

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 2000005
#define lb(x) (x&(-x))
namespace IO{
	template<typename T> inline void write(T x){
		if(x<0) putchar('-'),x=-x;
		if(x==0){
			putchar('0'); return ;
		}
		if(x>9) write(x/10);
		putchar(x%10+'0');
		return ;
	}
	template<typename T> inline void read(T &x){
		x=0; int w=1; char ch=getchar();
		while(!isdigit(ch)){
			if(ch=='-') w=-1; ch=getchar();
		}
		while(isdigit(ch))
			x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
		x*=w; return ;
	}
}
using namespace IO;
using namespace std;
const int INF=1e18,mx=1.1e6;
struct node{
	int a,b,id,l,r;
}e[N];
int n,m,L[N],R[N],ans[N];
vector<node>vt[N],vv[N];
struct BIT{
	int t[N];
	void init(){
		for(int i=1;i<=mx;i++) t[i]=-INF;
	}
	void clr(int x){
		for(register int i=x;i;i-=lb(i)) t[i]=-INF;
	}
	void add(int x,int y){
		for(register int i=x;i;i-=lb(i)) t[i]=max(t[i],y);
	}
	int query(int x){
		int res=-INF;
		for(register int i=x;i<=mx;i+=lb(i)) res=max(res,t[i]);
		return res; 
	}
}T;
struct BIT2{
	int t[N];
	void add(int x,int y){
		for(register int i=x;i<=mx;i+=lb(i)) t[i]+=y;
	}
	int query(int x){
		int res=0;
		for(register int i=x;i;i-=lb(i)) res+=t[i];
		return res; 
	}
}T2;
bool cmp(node x,node y){
	if(x.a!=y.a) return x.a<y.a;
	return x.b>y.b;
}
bool cmpp(node x,node y){
	return x.id>y.id;
}
void cdql(int l,int r){
	if(l==r) return;
	int mid=l+r>>1,j=l;
	cdql(l,mid),cdql(mid+1,r);
	stable_sort(e+l,e+mid+1,cmp);
	stable_sort(e+mid+1,e+r+1,cmp);
	for(register int i=mid+1;i<=r;i++){
		while(j<=mid&&e[j].a<=e[i].a) T.add(e[j].b,e[j].id),j++;
		L[e[i].id]=max(L[e[i].id],T.query(e[i].b));
	}
	for(int i=l;i<j;i++) T.clr(e[i].b);
}
void cdqr(int l,int r){
	if(l==r) return;
	int mid=l+r>>1,j=l;
	cdqr(l,mid),cdqr(mid+1,r);
	stable_sort(e+l,e+mid+1,cmp);
	stable_sort(e+mid+1,e+r+1,cmp);
	for(register int i=mid+1;i<=r;i++){
		while(j<=mid&&e[j].a<=e[i].a) T.add(e[j].b,-e[j].id),j++;
		R[e[i].id]=min(R[e[i].id],-T.query(e[i].b));
	}
	for(int i=l;i<j;i++) T.clr(e[i].b);
}
signed main(){
	read(n),read(m),T.init();
	for(register int i=1;i<=n;i++) read(e[i].a),e[i].a*=-1,L[i]=0,R[i]=n+1;
	for(register int i=1;i<=n;i++) read(e[i].b),e[i].b++,e[i].id=i;
	cdql(1,n),sort(e+1,e+n+1,cmpp),cdqr(1,n);
	for(register int i=1,l,r;i<=m;i++) read(l),read(r),vt[r].push_back(node{0,0,i,l,0});
	for(register int i=1;i<=n;i++){
		L[i]++,R[i]--;
		vv[i].push_back(node{0,0,1,L[i],i});
		vv[R[i]+1].push_back(node{0,0,-1,L[i],i});
	}
	for(int i=1;i<=n;i++){
		for(node val:vv[i]) T2.add(val.l,val.id),T2.add(val.r+1,-val.id);
		for(node val:vt[i]) ans[val.id]=T2.query(val.l);
	}
	for(int i=1;i<=m;i++) write(ans[i]),putchar('\n');
	return 0;
}
```
