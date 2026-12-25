长官这我哪会。

首先考虑建边的方式，我们发现，一个点至多向后面连三条边，那我们对答案进行一个宽松的限制：每次取   $\operatorname {mex}$，那答案至多为 4。

我们只需从小到大判断是否有解即可。

答案为 1：没有边。

答案为 2：容易发现这是黑白染色。

答案为 3：

我们进一步观察性质：这张图是一个 **平面图**，考虑若有交叉的边，则一定存在一条边不满足最靠前的规定（其实从这里根据四色定理也可以得出答案至多为 4）。

又发现这个平面图的边所构成的一定是若干三角形，考虑若有多边形一定会被中间的两个点切开。

我们对这张图的整体考虑，发现是若干桥连接了一些点双，且点双满足刚才分析的性质。

容易发现桥是没有用的，因为我们对所有点双求完答案后，若桥连接的两个点冲突，我们可以调整一整个点双使其不冲突，且对其它点双没有影响。

考虑类比黑白染色，搞一个逐个点确认的算法。

对于一个点双，我们找到相邻的两个点，枚举他们颜色的合法情况，然后我们就可以确定他们所在三角形中的剩下的那个点的颜色。确定当前三角形后又有一些新的三角形可以被确定，递归下去即可。

但是有点麻烦。

我们考虑邻接的两个三角形涂色的结构，发现一个可以顺时针读出 123，一个逆时针读出 123，那我们就可以将他们看做两种颜色，相邻三角形连边（即对偶图），跑黑白染色即可。

我们还能继续简化。

我们发现，黑白染色的不合法情况为有奇环，对应会原图为有一个点，有奇数个三角形以他为顶点（如图）：
![](https://cdn.luogu.com.cn/upload/image_hosting/5zcninhq.webp)

即有一个 **内部点** 度数为奇数。

一个点是内部点的充要条件是他的右边，右上，右下，左边一定要有点，这个容易证明。

对这个判断就好了！

答案为 4：前面都不合法。

就做完了。

Code ：
```cpp
#include<bits/stdc++.h>
#define int long long
#define P(x, y) make_pair(x, y)
#define PII pair<int,int>
#define c(x) cout << #x << " = " << x << endl;
#define lowbit(x) x &- x
//记得要开long long
//记得算空间,时间
//记得考虑边界情况
//记得换角度考虑
//多测要清空
//记得强制转换类型，比如1ll
//记得算一下大小，long long有可能不够
//左移右移这种东西，一定要注意类型
using namespace std;
const int inf=1e9;
const int N=1010;
struct node{
	int x,y;
}s[N];
int n;
int lst[N];
int id=0;
PII c[N];
vector<int> q[N],y[N]; 
void add(int a,int b)
{
	q[a].push_back(b);
	q[b].push_back(a);
}
bool check1()
{
	for(int i=1;i<=n;i++)
	{
		if(q[i].size()) return 0; 
	}
	return 1;
}
int col[N];
bool dfs(int u,int c)
{
	col[u]=c;
	bool fl=1;
	for(auto to:q[u])
	{
		if(!col[to]) fl&=dfs(to,3-c);
		else if(col[to]==c) fl=0;
	}
	return fl;
}
bool check2()
{
	bool fl=1;
	for(int i=1;i<=n;i++)
	{
		if(!col[i])
		{
			fl&=dfs(i,1);
		}
	}
	return fl;
} 
bool in[N];
void checkin()
{
	for(int i=1;i<=n;i++)
	{
		y[s[i].y].push_back(s[i].x);
	}
	for(int i=1;i<=1000;i++) sort(y[i].begin(),y[i].end());
	for(int i=1;i<=n;i++)
	{
		if(y[s[i].y][0]!=s[i].x&&lower_bound(y[s[i].y+1].begin(),y[s[i].y+1].end(),s[i].x)!=y[s[i].y+1].end()&&upper_bound(y[s[i].y].begin(),y[s[i].y].end(),s[i].x)!=y[s[i].y].end()&&lower_bound(y[s[i].y-1].begin(),y[s[i].y-1].end(),s[i].x)!=y[s[i].y-1].end())
		{
			in[i]=1;
		}
	}
}

bool check3()
{
	checkin();
	for(int i=1;i<=n;i++)
	{
		if(in[i]&&(int)q[i].size()%2==1) return 0;
	}
	return 1;
}
void init()
{
	for(int i=1;i<=n;i++)
	{
		col[i]=in[i]=0;
		q[i].clear();
	}
	for(int i=1;i<=1000;i++)
	{
		lst[i]=0;
		y[i].clear();
		c[i]={0,0};
	}
}
void solve()
{
	id++;
	cin>>n;
	for(int i=1;i<=n;i++)
	{
		cin>>s[i].x>>s[i].y;
		c[s[i].x]={s[i].y,i};
	}
	for(int i=1000;i>=1;i--)
	{
		if(!c[i].second) continue;
		for(int j=c[i].first-1;j<=c[i].first+1;j++)
		{
			if(lst[j])
				add(c[i].second,lst[j]);
		}	
		lst[c[i].first]=c[i].second;
	}
	int ans=0;	
	if(check1()) ans=1;
	else if(check2()) ans=2;
	else if(check3()) ans=3;
	else ans=4;
	printf("Case #%lld: %lld\n",id,ans);
	init();
}
signed main()
{
 	std::ios::sync_with_stdio(false);
 	cin.tie(0);
	int t;
	cin>>t;
	while(t--)
	{
		solve();
	}
 	return 0;
}
```
