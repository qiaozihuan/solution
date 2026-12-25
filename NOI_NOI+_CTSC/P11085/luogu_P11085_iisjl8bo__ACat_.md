点赞后看，养成好习惯。

前置知识：[决策单调性及其三大模型](https://www.luogu.com.cn/article/8nyr3b25)。

这题明显贪心，对于同一个班的排序后从小到大两个人分组。

按组编号为 $1,2,3,\cdots,n$。

我们对桌子排序，把 $l1\le l2\le r2 \le r1$ 的这种 $[l2,r2]$ 删掉，因为一定不优。

显然不同班的第 $i$ 组，都是用同一张桌子。我们把不同班的同一组合成一个大组。

~~考场错误思路，对于同一大组，觉得桌子有单峰性，直接二分。~~

观察每个大组，发现第 $i$ 个大组选择的桌子是 $x$，第 $i-1$ 个大组选择的桌子是 $y$，有 $y\le x$。这个是显然的。

也就是具有决策单调性，虽然没有明显的四边形不等式。直接分治。

> 定义一个 $solve(l,r,L,R)$ 的函数，表示当前分治区间为 $[l,r]$，决策区间为 $[L,R]$。  
> 我们为中点 $mid$，暴力在 $[L,R]$ 中找最优决策点 $pos$。  
> 由决策单调性可得，$[l,mid)$ 的决策最优点区间为 $[L,pos]$，$(mid,r]$ 的为 $[pos,R]$，这样只会递归 $\log n$ 层，每层每个数最多被检查常数次，于是时间复杂度为 $O(n\log n)$ 的。

为第 $i$ 大组找决策点时，可以花 $O(m\log m)$ 的时间预处理出排序后（注意排序单位不是**组**而是一个**人**）前缀和、后缀和。这样就可以双指针 $O(1)$ 获得一个桌子对该大组的代价。

于是时间复杂度为 $O(nm\log m+k\log n)$。

```cpp
#include<bits/stdc++.h>
#define fi first
#define se second
#define pi pair<ll,ll>
#define cint const int &
#define cll const ll &
typedef long long ll;
using namespace std;
const int N=4e5+100;
const ll inf=0x3f3f3f3f3f3f3f3f;
int m,n,k;
pi a[N];
vector<ll> b[N];
int st[N],top;
ll pre[N],suf[N],c[N];
ll ans;
void solve(int l,int r,int L,int R){
	if(l>r) return ;
	int mid=(l+r)>>1;
	for(int i=1;i<=m;i++) c[i]=b[i][mid*2-2],c[i+m]=b[i][mid*2-1];
	sort(c+1,c+1+2*m);
	for(int i=1;i<=2*m;i++) pre[i]=pre[i-1]+c[i];
	for(int i=2*m;i>=1;i--) suf[i]=suf[i+1]+c[i];
	ll best=inf;
	int hd=0,tl=0,pos=-1;
	for(int i=L;i<=R;i++){
		while(hd<=2*m&&c[hd]<=a[i].fi) hd++;
		while(tl<=2*m&&c[tl]<=a[i].se) tl++;
		ll tmp=(hd-1)*a[i].fi-pre[hd-1]+suf[tl]-(2*m-tl+1)*a[i].se;
		if(tmp<best) best=tmp,pos=i;
	}
	ans+=best;
	solve(l,mid-1,L,pos);
	solve(mid+1,r,pos,R);
}
int main(){
	freopen("class.in","r",stdin);
	freopen("class.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>m>>n>>k;
	for(int i=1;i<=k;i++) cin>>a[i].fi>>a[i].se;
	for(int i=1;i<=m;i++) b[i].resize(2*n);
	for(int i=1;i<=m;i++) for(int j=1;j<=2*n;j++) cin>>b[i][j-1];
	for(int i=1;i<=m;i++) sort(b[i].begin(),b[i].end());
	sort(a+1,a+1+k);
	for(int i=k;i>=1;i--){
		while(top&&a[st[top]].se<=a[i].se) top--;
		st[++top]=i; 
	}
	k=0;
	while(top) a[++k]=a[st[top--]];
	solve(1,n,1,k);
	cout<<ans;
	return 0;
}

```
