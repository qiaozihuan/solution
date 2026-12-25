首先看完题目，感觉有点不好做啊，想想突破口，然后发现一个特别蠢的东西，注意这个东西并没有什么用，那就是魔法之间的互相促就**可能**只在赚的少促就赚的多的情况下，这里之所以用可能因为我实测 80 分，但是这个错误的结论给我们找到了突破口。我们可以考虑将 $m$ 次魔法按照赚的钱数从小到大排序，赚的钱数计算方法为成品的卖价减去原料的成本。接下来的 dp 就非常显然了，先考虑计算出 $qwq_{i,j}$ 表示物品 $i$ 在使用 $j$ 次魔法的情况下的成本，怎么计算这个呢？很简单，对于每个魔法跑一个 01 背包即可，这部分是 $O(MNK^2)$ 的。然后统计答案设 $f_{i,j}$ 表示用了 $i$ 元成本 $j$ 次魔法能赚的最多的钱，这个对每个物品做一个完全背包即可，这部分是 $O(NVK^2)$ 的，答案就是 $f_{v,k}$。然后就有了下面的代码。

```cpp
#include<bits/stdc++.h>
#define int long long
#define pb push_back
#define il inline
#define re register
#define pii pair<int,int>
#define fs first
#define sc second
using namespace std;
il int read()
{
	re int x=0;
	re char c=getchar();
	while(c<'0'||c>'9')
		c=getchar();
	while(c>='0'&&c<='9'){
		x=x*10+c-'0';
		c=getchar();
	}
	return x;
}
const int N=66;
const int K=66;
const int M=246;
struct qwq_{
	int a;
	vector<int> d;
};
qwq_ b[M];
int n,m,v,k,qwq[N][K],g[2][K],f[1006][K];
pii a[N];
il int max(re int x,re int y){return x>y?x:y;}
il int min(re int x,re int y){return x<y?x:y;}
signed main()
{
	n=read(),m=read(),v=read(),k=read();
	for(re int i=1;i<=n;i++)
		for(re int j=0;j<=k;j++)
			qwq[i][j]=1e15;
	for(re int i=1;i<=n;i++)
		a[i].fs=read(),a[i].sc=read(),qwq[i][0]=a[i].fs;
	for(re int i=1;i<=m;i++){
		b[i].a=read();
		re int x=read();
		b[i].d.pb(0);
		for(re int j=1;j<=x;j++)
			b[i].d.pb(read()),b[i].d[0]+=a[b[i].d[j]].sc;
		b[i].d[0]=a[b[i].a].sc-b[i].d[0];
	}
	sort(b+1,b+1+m,[](re qwq_ x,re qwq_ y){return x.d[0]<y.d[0];});
	for(re int i=1;i<=m;i++){
		for(re int i=0;i<=k;i++)
			g[0][i]=g[1][i]=1e15;
		g[0][0]=0;
		for(re int j=1;j<b[i].d.size();j++){
			for(re int i=0;i<=k;i++)g[j&1][i]=1e15;
			for(re int x=0;x<k;x++)
				for(re int y=0;y<=x;y++)
					g[j&1][x]=min(g[j&1][x],g[j&1^1][x-y]+qwq[b[i].d[j]][y]);
		}
		for(re int j=1;j<=k;j++)
			qwq[b[i].a][j]=min(qwq[b[i].a][j],g[b[i].d.size()&1^1][j-1]);
	}
//	for(re int i=1;i<=n;i++){
//		for(re int j=0;j<=k;j++)
//			printf("%lld ",qwq[i][j]);
//		printf("\n");
//	}
	for(re int i=1;i<=n;i++)
		for(re int j=0;j<=v;j++)
			for(re int x=0;x<=k;x++)
				for(re int y=0;y<=x;y++)
					if(j>=qwq[i][y])
						f[j][x]=max(f[j][x],f[j-qwq[i][y]][x-y]+a[i].sc-qwq[i][y]);
	printf("%lld\n",f[v][k]);
	return 0;
}
```

惊喜的发现只有 80 分，想了想，觉得是开头的那个贪心有问题，然后被自己蠢哭了，我们不需要排序，只需要正着做一次，再倒着做一次不就好了吗？呜呜呜，我太菜了，别嘲讽我。

***AC code:***

```cpp
#include<bits/stdc++.h>
#define int long long
#define pb push_back
#define il inline
#define re register
#define pii pair<int,int>
#define fs first
#define sc second
using namespace std;
il int read()
{
	re int x=0;
	re char c=getchar();
	while(c<'0'||c>'9')
		c=getchar();
	while(c>='0'&&c<='9'){
		x=x*10+c-'0';
		c=getchar();
	}
	return x;
}
const int N=66;
const int K=66;
const int M=246;
struct qwq_{
	int a;
	vector<int> d;
};
qwq_ b[M];
int n,m,v,k,qwq[N][K],g[2][K],f[1006][K];
pii a[N];
il int max(re int x,re int y){return x>y?x:y;}
il int min(re int x,re int y){return x<y?x:y;}
il void solve()
{
	for(re int i=1;i<=m;i++){
		for(re int i=0;i<=k;i++)
			g[0][i]=g[1][i]=1e15;
		g[0][0]=0;
		for(re int j=1;j<b[i].d.size();j++){
			for(re int i=0;i<=k;i++)g[j&1][i]=1e15;
			for(re int x=0;x<k;x++)
				for(re int y=0;y<=x;y++)
					g[j&1][x]=min(g[j&1][x],g[j&1^1][x-y]+qwq[b[i].d[j]][y]);
		}
		for(re int j=1;j<=k;j++)
			qwq[b[i].a][j]=min(qwq[b[i].a][j],g[b[i].d.size()&1^1][j-1]);
	}
	return;
}
signed main()
{
	n=read(),m=read(),v=read(),k=read();
	for(re int i=1;i<=n;i++)
		for(re int j=0;j<=k;j++)
			qwq[i][j]=1e15;
	for(re int i=1;i<=n;i++)
		a[i].fs=read(),a[i].sc=read(),qwq[i][0]=a[i].fs;
	for(re int i=1;i<=m;i++){
		b[i].a=read();
		re int x=read();
		b[i].d.pb(0);
		for(re int j=1;j<=x;j++)
			b[i].d.pb(read());
	}solve();reverse(b+1,b+1+m);solve();
	for(re int i=1;i<=n;i++)
		for(re int j=0;j<=v;j++)
			for(re int x=0;x<=k;x++)
				for(re int y=0;y<=x;y++)
					if(j>=qwq[i][y])
						f[j][x]=max(f[j][x],f[j-qwq[i][y]][x-y]+a[i].sc-qwq[i][y]);
	printf("%lld\n",f[v][k]);
	return 0;
}
```
