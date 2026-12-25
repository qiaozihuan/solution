很常规的一个题。

遇到这种最小生成树题，难度一般都在建图和缩减有效边上。我们从这个角度看待问题，需要简化边权表达式，令 $x<y$：

$\min(x \bmod y,y \bmod x) = \min(x,y \bmod x)=y \bmod x$。

边权即较大数对较小数取模的值，考虑对原数组去重并从小到大排序，便于处理问题，并且答案显然不变。

对于点 $i$，其点权为 $x=a_i$，考虑其实际上的有效边：即枚举正整数 $k$，要求另外一个数落在 $[kx,(k+1)x)$ 上。并且这个数最小。

这只是一个感性的猜想，我们还需要证明它的正确性。首先，在枚举一个固定的 $k$ 时设有两条边 $(x,y)$ 与 $(x,z)$。其中 $a_y<a_z$。

若直接连接 $x-z$ 使得其联通则代价为 $a_z\bmod a_x$ 即 $a_z - ka_x$。若连接 $x-y-z$ 代价为 $a_y-ka_x+a_z-a_y$。注意 $a_z \bmod a_y$ 等于 $a_z - a_y$，因为有 $a_z>a_y$ 且 $a_z<2a_y$。

所以我们猜想是正确的，边集近似于调和级数 $O(n \ln V)$。但实际运行远超这个量级，大概在 $3.7 \times 10^7$ 左右。

说一下实现细节：卡常是必须的，为了规避排序我们可以用值域 $V$ 个 vector 存边，然后依次遍历做到排序效果。并查集可以加上按秩合并，并且在加入了 $n-1$ 条边立即输出答案即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5,M=1e7+5;
int n,a[N],f[N],len,siz[N];
struct Point{
	int u,v;
};int V;
vector <Point> g[M];
inline int getf(int u){
	if(f[u]==u)return u;
	return f[u]=getf(f[u]);
}
long long ans;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin >> n;
	for(int i = 1;i <= n;i++)cin >> a[i],siz[i]=1;sort(a+1,a+1+n);
	n=unique(a+1,a+1+n)-a-1;V=a[n];
	for(register int i = 1;i <= n;i++){
		f[i]=i;
		for(register int j = 1;j*i <= V;j++){
			int id=lower_bound(a+i+1,a+1+n,j*a[i])-a;
			if(id<=n&&a[id]<(j+1)*a[i])g[a[id]%a[i]].push_back((Point){i,id});
		}
	}
	int cnt=0;
	for(register int i = 0;i <= V;i++){
		for(int j = 0;j < g[i].size();j++){	
			if(cnt==n-1){
				cout << ans;
				exit(0);
			}
			int x=g[i][j].u,y=g[i][j].v;
			x=getf(x),y=getf(y);
			if(x==y)continue;
			if(siz[x]<siz[y])swap(x,y);
			f[y]=x,siz[x]+=siz[y];
			cnt++;ans+=i;
		}
	}
	return 0;
}

```
