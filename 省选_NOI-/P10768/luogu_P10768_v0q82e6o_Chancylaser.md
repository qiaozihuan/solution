## $\mathcal{Preface}$

1. 此做法为[是青白呀](https://www.luogu.com.cn/user/359270)题解中提到的二分做法的详细讲解。

2. 经作者测试，此做法不需要卡常，请放心食用。

3. 以下将最大数据的 $n,m$ 视为同阶。

## $\mathcal{Solution} $

形式化题面题目已经给出，故此处不再重复。

### 引子

观察数据范围，很容易想到前三个 sub 的暴力做法。具体的，我们可以将完全图先按照 kruskal 那种方式存起来。为了保证图连通，我们应先用 kruskal 求出完全图的最小生成树，然后再尽量添加除树边外的尽量小的边。时间复杂度 $\mathcal{O(n^2\log n)}$，瓶颈为对这些边的排序。

[参考代码](https://www.luogu.com.cn/record/176605885)。

### 正解

显然，为了通过所有数据，我们并不能像引子那样求最小生成树，需要找到更快的方法。

相对于一般的求最小生成树的题目，此题的边集是完全图。那么可以想到将每个点的权值排序。我们设排完序后的点权序列是 $b$。当然，排序后每个值所对应原序列的编号也要记下来，因为最后要输出每一条边。

我们设一个点的编号是 $i$。
1. 若 $b_i < 0$，那么与它相连的最小的边另一个端点编号一定是 $n$。

2. 若 $b_i > 0$，那么与它相连的最小的边另一个端点编号一定是 $1$。

3. 若 $b_i = 0$，那么与它相连的所有边权值都会是 $0$，那么我们将这一类归为上两类其中之一即可，下面的讲解以及代码我都归入了第一类。

-----------------------------------------

很显然，如果对于每个 $i\in[1,n]$，我们都像上面一样连边，会多出来一条边。考虑多出来的那条边会有哪些情况。

1. $b_1 > 0$，即所有点权大于零，那么 $i=1$ 时会连自环。

2. $b_n \le 0$，即所有点权小于等于零，那么 $i=n$ 时会连自环。

3. $b_1 \le 0,b_n>0$，此时 $1\leftrightarrow  n$ 这条双向边会连两次。

那么，将这条边去掉，其余 $n-1$ 条便为树边。

----------------------------------

接下来我们应添加剩下 $m-n+1$ 条非树边。注意，这些边的边权并不一定比树边的边权大，因为树边是为了图连通而迫不得已连接的。

根据上面找最小生成树的思路，我们发现，如果一个点的点权小于零，那么我们对他连边一定是连排完序后的序列后缀所对应的点，反之如果一个点的点权大于零，则是连序列前缀所对应的点。这样才能保证最后的图边权之和最小。

------------------------------------

对于二分敏感的同学很快就能反应过来：唉？二分最后的图中的最大边权，最后判断所有能连的边是否大于等于 $m$ 不就行了吗？

然后需要注意一些细节，假设最后二分到的最大边权为 $val$，那么小于 $val$ 的边显然都可以加上去了，但是等于 $val$ 的边需要一条一条加，防止最后的边大于 $m$。

----------------------------

大概思路确实是这样，对自己能力自信的同学可以看到这里，去写写试试。我在这里说一些坑点及技巧，以便大家不被浪费时间。

1. 注意二分左边界必须设到负无穷**而不是树边的最大值**，如上面所说：非树边的边权并不一定比树边的边权大，因为树边是为了图连通而迫不得已连接的。因为我们二分的目的是添加非树边，默认树边已经连完了。

2. 添加边时，先添加树边，保证图连通。然后再添加小于 $val$（意义如上）的边，最后添加等于 $val$ 的边。时刻注意添加的边不要重了（因为是无向图）。

3. 写二分的 $check$ 时，设目前二分的最大边权为 $mid$，我们只计算除树边的边，最后边权小于等于 $mid$ 的边的数量 $sum\ge 2*m-2*(n-1)$ 即可。乘二的原因是计数时将重边加上比较好算，最后与目标值（即 $2*m-2*(n-1)$）的二倍比较即可。

时间复杂度瓶颈在于二分，设输入的点权最大值为 $s$，则计算得时间复杂度为 $\mathcal{O(n \log s)}$。

具体实现请看代码。


```cpp
#include<bits/stdc++.h>
#define int long long
#define PII pair<int,int>
using namespace std;
typedef long long LL;
const int N=1e6+5,INF=1e12;

int n,m;

struct qwq{
	int pos,sum;
}a[N];

bool cmp(const qwq &x,const qwq &y){
	return x.sum<y.sum;
}
int pos[N];

bool check(int mid){
	int sum=0;
	for(int i=1;i<=n;i++){
		if(a[i].sum<=0){
			int mx=n;
			for(int j=mx;j>=1;j--){
				if(a[i].sum * a[j].sum > mid) break;
				if(i==j || pos[i]==j || pos[j]==i) continue;
				sum++;
			}
		}
		else{
			int mx=1;
			for(int j=mx;j<=n;j++){
				if(a[i].sum * a[j].sum > mid) break;
				if(i==j || pos[i]==j || pos[j]==i) continue;
				sum++;				
			}
		}
		if(sum>=2*m-2*(n-1)) return 1;
	}
//	cout<<sum<<"\n";
	return 0;
}

int ans1[N],ans2[N],tot;
vector<PII> vec;
signed main(){
	scanf("%lld%lld",&n,&m);
	for(int i=1;i<=n;i++){
		scanf("%lld",&a[i].sum);
		a[i].pos=i;
	}
	sort(a+1,a+n+1,cmp);

	for(int i=1;i<=n;i++){
		if(a[i].sum<=0) pos[i]=n;
		else pos[i]=1;
	}
	if(pos[1]==1) pos[1]=-1;
	else if(pos[n]==n) pos[n]=-1;
	else if(pos[1]==n && pos[n]==1) pos[1]=-1;
	
	int mx=-INF;
	for(int i=1;i<=n;i++){
		if(pos[i]==-1) continue;
		mx=max(mx,a[i].sum*a[pos[i]].sum);
	}
	
	int l=-INF, r=INF, ans=mx;
	while(l<=r){
		int mid=(l+r)>>1;
		if(check(mid)){
			ans=mid;
			r=mid-1;
		}
		else l=mid+1;
	}
	
//	cout<<"ANS: "<<ans<<" "<<"\n";
//	check(ans);
//	cout<<"mx: "<<mx<<"\n";
	
	int zans=0;
	for(int i=1;i<=n;i++)
		if(~pos[i]){
			zans+=a[i].sum*a[pos[i]].sum;
			ans1[++tot]=a[i].pos;
			ans2[tot]=a[pos[i]].pos;
		}
	
	int sum=m-n+1;
	for(int i=1;i<=n;i++){
		if(!sum) break;
		if(a[i].sum<=0){
			for(int j=n;j>=1;j--){
				if(!sum) break;
				int nw=a[i].sum*a[j].sum;
				if(nw>ans) break;
				if(i>=j) continue;
				if(pos[i]==j || pos[j]==i) continue;
				else{
					if(nw==ans)
						vec.push_back({i,j});
					else{
						zans+=nw;
						ans1[++tot]=a[i].pos;
						ans2[tot]=a[j].pos;
						sum--;
					}
				}
			}
		}
		else{
			for(int j=1;j<=n;j++){
				if(!sum) break;
				int nw=a[i].sum*a[j].sum;
				if(nw>ans) break;
				if(i>=j) continue;
				if(pos[i]==j || pos[j]==i) continue;
				else{
					if(nw==ans)
						vec.push_back({i,j});
					else{
						zans+=nw;
						ans1[++tot]=a[i].pos;
						ans2[tot]=a[j].pos;
						sum--;
					}
				}
			}
		}
	}	
	
	for(auto i:vec){
		if(!sum) break;
		sum--;
		int l=i.first, r=i.second;
		zans+=a[l].sum * a[r].sum;
		ans1[++tot]=a[l].pos;
		ans2[tot]=a[r].pos;
	}
	
	printf("%lld\n",zans);
	for(int i=1;i<=tot;i++)
		printf("%lld %lld\n",ans1[i],ans2[i]);
	return 0;
}
```
