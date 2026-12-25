先考虑[简单版](https://www.luogu.com.cn/problem/P7299)，经过在纸上的一些模拟，我们不难发现，奶牛们的移动轨迹将会变成一个个环，一个环可能由一个或多个奶牛构成。

具体表现为，一头奶牛在经过一轮 $k$ 次交换后，将会到达一个新位置，然后将会并上新位置在一轮中所能产生的贡献。

所以，我们不妨将每一固定位置在一轮中经过的位置加入一个 vector 中。然后将其与下一轮的开始位置既其这一轮的结束位置用并查集进行合并。

最后，用 set 统计每一个并查集的元素数量即可，每个并查集内的答案是相同的，因为时间无限。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=2e5+5;
const int mod=1e9+7;
int T=1,n,k,m;
int s[maxn],fa[maxn];
vector<int>v[maxn];
set<int>ans[maxn];
int get_fa(int x)
{
	return fa[x]==x?x:fa[x]=get_fa(fa[x]);
}
void solve()
{
//	cout<<((double)(sizeof(a)+sizeof(b))/1024/1024);
	scanf("%lld%lld",&n,&k);
	for(int i=1;i<=n;i++){
		s[i]=i;
		fa[i]=i;
		v[i].push_back(i);
	}
	for(int i=1;i<=k;i++){
		int x,y;
		scanf("%lld%lld",&x,&y);
		v[s[x]].push_back(y);
		v[s[y]].push_back(x);
		swap(s[x],s[y]);
	}
	for(int i=1;i<=n;i++){
		int uu=get_fa(i);
		int vv=get_fa(s[i]);
		fa[uu]=vv;
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<v[i].size();j++){
			int uu=get_fa(i);
			ans[uu].insert(v[i][j]);
		}
	}
	for(int i=1;i<=n;i++){
		int uu=get_fa(i);
		printf("%d\n",ans[uu].size());
	}
}
signed main()
{
	//freopen("1.in","r",stdin);
	//freopen("1.out","w",stdout);
	//scanf("%lld",&T);
	while(T--){
		solve();
	}
	return 0;
}
//dyyyyds
```
接下来考虑当前的问题，因为时间有限，有一些环将不能走完。

设 $t1$ 表示能走的完整循环的个数，$t2$ 表示最后走的不满一个循环的个数。

循环每一个点，同时开一个桶，记录颜色出现几次，维护两个函数，用于处理加上或减去 vector 中一段元素后的当前位置总数。

如果没有标记，说明是新环，并进行处理。

考虑先判断一个环能否在 $t1$ 时间内走完，如果能，就将环内所有答案都更新，打上标记。

不然，在判断过程中，我们将维护出当前点所经历的环上区间左右端点 $l$ 与 $r$。

类似于滑动窗口，只不过滑动距离由跳舞指令而定，在环上移动，同时打上标记。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int maxn=2e5+5;
const int mod=1e9+7;
int T=1,n,k,m,tot,t1,t2,num,r;
int s[maxn],nxt[maxn],cnt[maxn],vis[maxn],ans[maxn],Q[maxn];
vector<pair<int,int>>v[maxn];
void ins(int p,int x)
{
	for(int i=0;i<v[p].size();i++){
		if(v[p][i].first>x){
			return;
		}
		int &col=cnt[v[p][i].second];
		col++;
		if(col==1){
			num++;
		}
	}
}
void del(int p,int x)
{
	for(int i=0;i<v[p].size();i++){
		if(v[p][i].first>x){
			break;
		}
		int &col=cnt[v[p][i].second];
		col--;
		if(!col){
			num--;
		}
	}
}
void solve()
{
//	cout<<((double)(sizeof(a)+sizeof(b))/1024/1024);
	scanf("%lld%lld%lld",&n,&k,&m);
	t1=m/k,t2=m%k;
	for(int i=1;i<=n;i++){
		s[i]=i;
		v[i].push_back({0,i});
	}
	for(int i=1;i<=k;i++){
		int x,y;
		scanf("%lld%lld",&x,&y);
		v[s[x]].push_back({i,y});
		v[s[y]].push_back({i,x});
		swap(s[x],s[y]);
	}
	for(int i=1;i<=n;i++){
		nxt[s[i]]=i;
	}
	for(int i=1;i<=n;i++){
		if(vis[i]){
			continue;
		}
		bool flag=0;
		int l=1,r=0;
		for(int p=i,t=1;t<=t1;p=nxt[p],t++){//p:当前位置,t:时间/第几步
			if(p==i&&t>1){
				flag=1;
				break;
			}
			ins(p,k);//都加进去
			Q[++r]=p;
		}
		if(flag){//走完一个循环
			ans[i]=num;vis[i]=1;del(i,k);
			for(int p=nxt[i];p!=i;p=nxt[p]){
				del(p,k);
				ans[p]=ans[i];
				vis[p]=1;
			}
			continue;
		}
		nxt[0]=i;
		for(int p=i,t=1;p!=i||t==1;p=nxt[p],t++){
			ins(nxt[Q[r]],t2);//时限之前加进去
			ans[p]=num;vis[p]=1;
			del(nxt[Q[r]],t2);
			ins(nxt[Q[r]],k);
			del(p,k);
			l++;r++;Q[r]=nxt[Q[r-1]];
		}
		for(int j=l;j<=r;j++){
			del(Q[j],k);
		}
	}
	for(int i=1;i<=n;i++){
		printf("%lld\n",ans[i]);
	}
}
signed main()
{
	//freopen("1.in","r",stdin);
	//freopen("1.out","w",stdout);
	//scanf("%lld",&T);
	while(T--){
		solve();
	}
	return 0;
}
//dyyyyds
```
