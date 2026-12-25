好，模拟。  
首先让我们想想题目让我们求什么，如果只有两个学生 $x,y$，而要求满足第 k 个老师（即学科）的要求时如何计算出最小的 $p_k$。不妨设 $a_{x,k}<a_{y,k}$，很显然我们只关注 $a_{y,k}-a_{x,k}$ 和最大的 $a_{x,j}-a_{y,j}$。  
为什么呢？总权重只有 1，如强制分给第 $k$ 个学科，剩下的权重应全部分给**差值**最大的另一门学科，这样的情况是最容易使得 $x$ 超过 $y$ 的。  
我们记 $d_1=a_{y,k}-a_{x,k},d_2=a_{x,j}-a_{y,j}$，设分给 $k$ 的权重为 $x$，那么我们有：  
$$d_1x \ge d_2(1-x)$$  
时可以保证 $x$ 一定不能超过 $y$，注意到 $d_1+d_2$ 是正数，那么 $x$ 的最小值为 $\frac{d_2}{d_1+d_2}$  
此时我们就有了一个 $\mathcal(n^2m)$ 的暴力算法，具体来说，算出每对学生之间的 $d_2$，记为 $d_{i,j}$。然后枚举每个学科 $k$，再枚举每对学生，要求他们都不能超越，即求每对学生之间的 $x$ 的最大值。  

从数据上来看， $nm \le 2\times10^5$ 启示我们分类讨论。  
我们已经解决了 $n$ 较小的情况，当 $n<m$ 即 $n\le \sqrt {2\times10^5}$ 时可以通过。  
考虑 $m<n$ 的时候，这个时候学生大小 $n$ 没有保证，因此枚举所有学生对的方法是不可行的。  
我们依然枚举学科 $k$，并对学生按照该科目排序。  
断言：最大的 $x$ 一定存在于排序后相邻两个学生之间。  
证明：排序后，若存在三个学生 $i,j,k$ 满足 $i>j>k$，和一个 $x$ 使得 $k$ 能超过 $i$，那么 $j$ 一定会是以下两种情况之一：  
1.$j$ 超过了 $i$  
2.$k$ 超过了 $j$  
因此，最**紧**的限制一定存在于排序后相邻两个学生之间。
排序后，相邻的两个学生之间暴力求出最大的 $d_2$ 再用刚刚的公式计算即可。  
值得一提的是：若考虑一个科目时，两个学生出现同分的情况，这两个学生之间的贡献是不需要计算的，而需要将这两个学生合并，具体来说就是对应位置取最大值/最小值。然后再和不同分的学生计算。  
代码还是比较丑的。  

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+5, P=998244353;
using ll=long long;
struct Frac{
	ll f, m;	
}; 
ll fsp(ll a, ll b=P-2) {
	ll c=1;
	for(; b; b>>=1, a=a*a%P)
		if(b&1) c=c*a%P;
	return c;
}
bool sml(const Frac &a, const Frac &b) {
	return a.f*b.m<b.f*a.m;
}

int n, m, id[N];
vector<vector<int> > a, b, c;
int mxs[500][500];
void solve() {
	scanf("%d %d", &n, &m);
	a.clear(); 
	a.resize(n+5);
	for(int i=1; i<=n; i++) a[i].resize(m+5);
	for(int i=1; i<=n; i++)
		for(int j=1; j<=m; j++) {
			scanf("%d", &a[i][j]);
		}
	
	if(n<m) { //从这里开始就是分类讨论了 /ll 
		for(int i=1; i<=n; i++)
			for(int j=1; j<=n; j++)
				mxs[i][j]=0;
		for(int i=1; i<=n; i++) {
			for(int j=1; j<=n; j++) {
				for(int k=1; k<=m; k++) {
					int d=a[i][k]-a[j][k];
					mxs[i][j]=max(mxs[i][j], d);
				}
			}
		}
		for(int k=1; k<=m; k++) {
			Frac mx; mx.f=0, mx.m=1;
			for(int i=1; i<=n; i++) {
				for(int j=1; j<=n; j++) {
					int d=a[j][k]-a[i][k];
					if(d<=0) continue ;
					int mxd=mxs[i][j];
					if(mxd==0) continue ;
					Frac tmp; tmp.f=mxd; tmp.m=d+mxd;
					if(sml(mx, tmp)) {
						mx=tmp;
					}
				}
			}
			printf("%d\n", 1ll*mx.f*fsp(mx.m)%P);
		}
		
	} else {
		for(int k=1; k<=m; k++) {
			c=b=a;
			for(int i=1; i<=n; i++) id[i]=i;
			sort(id+1, id+1+n, [&](int x, int y) {return a[x][k]<a[y][k];});
			int tot=1;
			for(int j=1; j<=m; j++) c[tot][j]=b[tot][j]=a[id[1]][j];
			for(int i=1; i<n; i++) {
				int x=id[i], y=id[i+1];
				if(a[y][k]!=a[x][k]) { 
					++tot;
					for(int j=1; j<=m; j++)
						c[tot][j]=b[tot][j]=a[y][j]; 
				} else 
					for(int j=1; j<=m; j++)
						b[tot][j]=max(b[tot][j], a[y][j]),
						c[tot][j]=min(c[tot][j], a[y][j]);
			}
			Frac mx; mx.f=0, mx.m=1;
			for(int i=1; i<tot; i++) {
				int mxd=0, x=i, y=i+1;	
				int d=b[y][k]-b[x][k];
				
				
				for(int j=1; j<=m; j++) {
					if(j==k) continue ;
					if(b[x][j]-c[y][j]>mxd) mxd=b[x][j]-c[y][j]; 
				}
				if(!mxd) continue ;
				Frac tmp;
				tmp.f=mxd, tmp.m=d+mxd;
				if(sml(mx, tmp)) mx=tmp;
			}
			printf("%d\n", 1ll*mx.f*fsp(mx.m)%P);
		}
	}
}
int main() {
	int T;
	scanf("%d", &T);
	while(T--) solve();
	return 0;
}
```
