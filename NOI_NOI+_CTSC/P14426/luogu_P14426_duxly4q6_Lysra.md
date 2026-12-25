### [P14426 [JOISC 2014] 稻草人 / Scarecrows](https://www.luogu.com.cn/problem/P14426)

**标签：cdq 分治，扫描线，树状数组，单调栈**

### Solution

遇到这种任意两两配对的问题肯定要考虑分治。

考虑先把所有点按 $x$ 坐标排序，然后做 cdq，然后考虑左侧点对右侧点的贡献，这时就不用再考虑 $x$ 的大小了，因为左侧点的 $x$ 恒小于右侧点。

考虑对右侧点的 $y$ 扫描线，可能产生贡献的左侧点一定是从 $mid$ 处到达该点位置的 $y_{\max}$，也就是后缀 $\max$，同时这个点的 $y'$ 坐标应当小于当前扫到的右侧点的 $y$。

因此我们可以每次用双指针加入新的左侧点，同时用单调栈维护合法的左侧点。

但做完了吗？发现我们还没有考虑右侧点包含在矩形中的情况。这个只要动态用 BIT 维护每个 $i$ 满足 $x_i>x_j\land y_i>y_j$ 的 $j_{\max}$，每次累积贡献时只考虑 $y\in(y_{j_{\max}},y_i]$ 的左侧点即可。

时间复杂度 $O(n\log^2n)$。

### Code

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 1000005
#define lb(x) (x&(-x))
using namespace std;
struct node{
	int x,y;
}e[N],stk[N];
int n,tp,ans,tot,a[N];
struct BIT{
	int t[N];
	void add(int x,int y){
		for(int i=x;i<=tot;i+=lb(i)) t[i]+=y;
	}
	void clr(int x){
		for(int i=x;i<=tot;i+=lb(i)) t[i]=0;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lb(i)) res+=t[i];
		return res;
	}
}T;
struct BIT2{
	int t[N];
	void add(int x,int y){
		for(int i=x;i<=tot;i+=lb(i)) t[i]=max(t[i],y);
	}
	void clr(int x){
		for(int i=x;i<=tot;i+=lb(i)) t[i]=0;
	}
	int query(int x){
		int res=0;
		for(int i=x;i;i-=lb(i)) res=max(res,t[i]);
		return res;
	}
}T2;
bool cmp(node x,node y){
	return x.x<y.x;
}
bool cmp2(node x,node y){
	return x.y<y.y;
}
void cdq(int l,int r){
	if(l==r) return;
	int mid=l+r>>1,j=l;
	cdq(l,mid),cdq(mid+1,r),tp=0;
	sort(e+l,e+mid+1,cmp2);
	sort(e+mid+1,e+r+1,cmp2);
	for(int i=mid+1;i<=r;i++){
		while(j<=mid&&e[j].y<=e[i].y){
			while(tp&&e[j].x>stk[tp].x) T.add(stk[tp--].y,-1);
			stk[++tp]=e[j],T.add(e[j++].y,1);
		}
		ans+=tp-T.query(T2.query(e[i].x)),T2.add(e[i].x,e[i].y);
	}
	for(int k=l;k<j;k++) T.clr(e[k].y);
	for(int k=mid+1;k<=r;k++) T2.clr(e[k].x);
}
signed main(){
	ios::sync_with_stdio(false);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>e[i].x>>e[i].y,a[++tot]=e[i].x,a[++tot]=e[i].y;
	sort(a+1,a+tot+1),tot=unique(a+1,a+tot+1)-(a+1);
	for(int i=1;i<=n;i++){
		e[i].x=lower_bound(a+1,a+tot+1,e[i].x)-a;
		e[i].y=lower_bound(a+1,a+tot+1,e[i].y)-a;
	}
	sort(e+1,e+n+1,cmp),cdq(1,n),cout<<ans;
	return 0;
}
```
