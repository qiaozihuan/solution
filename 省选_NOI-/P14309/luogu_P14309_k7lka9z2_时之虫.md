场外口胡选手。

省流：考虑 $\sum c_i$ 为偶数且不带交换版本的贪心，然后套上 DP 处理下关键点加删就做完了。

---

首先考虑如果 $\sum c_i$ 为偶数且不带交换怎么做。

一个自然的贪心是从下往上能匹配则匹配。可以发现这样路径两两没有交边，是最优的。

接下来加上了交换，删一个关键点（如果 $\sum c_i$ 是奇数必须删掉一个）这种操作后就很难再直接贪心做了，于是考虑直接 DP。

显然交换一个 0 和一个 1 才是有意义的。所以交换同样可以变成删一个点加一个点。

于是直接顺着上面贪心的想法 DP 即可。设 $dp_{u,x,y,z}$ 表示 子树 $u$ 内，删了 $x$ 个点，加了 $y$ 个点，子树内是否有需要往外匹配的点 即可。转移平凡。

复杂度 $O(n)$，大常。

### code

```cpp
#include <bits/stdc++.h>
//#include <windows.h>
//taskkill /f /im 未命名1.exe
#define ED cerr<<endl;
#define TS cerr<<"I AK IOI"<<endl;
#define cr(x) cerr<<x<<endl;
#define cr2(x,y) cerr<<x<<" "<<y<<endl;
#define cr3(x,y,z) cerr<<x<<" "<<y<<" "<<z<<endl;
#define cr4(x,y,z,w) cerr<<x<<" "<<y<<" "<<z<<" "<<w<<endl;
#define pr(a,l,r) for(int i=l;i<=r;++i) cerr<<a[i]<<' ';ED
#define popcnt __builtin_popcount
#define all(s) s.begin(),s.end()
#define bstring basic_string
//#define add(x,y) (x+=y)%=mod
#define pii pair<int,int>
#define epb emplace_back
#define pb push_back
#define mk make_pair
#define ins insert
#define fi first
#define se second
#define ll long long
#define ull unsigned long long
using namespace std;
const int N=1e6+5,mod=1e9+7;
const ll INF=1e18;
int t,n,m;
int a[N];ll dep[N];
ll dp[N][3][2][2],tmp[3][2][2];
//删除 添加 是否有未匹配 

struct edge {
	int ne,to,w;
}e[N<<1];int head[N],tot=0;

void add(int u,int v,int w) {
	e[++tot]={head[u],v,w},head[u]=tot;
}

void dfs(int u,int fa) {
	memset(dp[u],0x3f,sizeof(dp[u]));
	if(a[u]) {
		dp[u][1][0][0]=0,dp[u][0][0][1]=dep[u];
	}
	else dp[u][0][0][0]=0,dp[u][0][1][1]=dep[u];
	
	for(int i=head[u];i;i=e[i].ne) {
		int to=e[i].to;
		if(to==fa) continue;
		dep[to]=dep[u]+e[i].w,dfs(to,u);
		for(int x1=0;x1<3;++x1) {
			for(int y1=0;y1<2;++y1) {
				for(int op=0;op<2;++op) {
					tmp[x1][y1][op]=dp[u][x1][y1][op];
				}
			}
		}
		memset(dp[u],0x3f,sizeof(dp[u]));
		for(int x1=0;x1<3;++x1) {
			for(int y1=0;y1<2;++y1) {
				for(int x2=0;x2<3-x1;++x2) {
					for(int y2=0;y2<2-y1;++y2) {
						ll &x=dp[u][x1+x2][y1+y2][0];
						x=min(x,tmp[x1][y1][1]+dp[to][x2][y2][1]-2*dep[u]);
						x=min(x,tmp[x1][y1][0]+dp[to][x2][y2][0]);
						ll &y=dp[u][x1+x2][y1+y2][1];
						y=min(y,tmp[x1][y1][0]+dp[to][x2][y2][1]);
						y=min(y,tmp[x1][y1][1]+dp[to][x2][y2][0]);
					}
				}
			}
		}
	} 
}

int main()
{
	scanf("%d",&n);int op=0;
	for(int i=1;i<=n;++i) {
		scanf("%d",&a[i]);
		op^=(a[i]&1);
	}
	int u,v,w;
	for(int i=1;i<=n-1;++i) {
		scanf("%d%d%d",&u,&v,&w);
		add(u,v,w),add(v,u,w);
	}
	dfs(1,-1);
	printf("%lld\n",min(dp[1][op][0][0],dp[1][1+op][1][0]));
	return 0;
}
```
