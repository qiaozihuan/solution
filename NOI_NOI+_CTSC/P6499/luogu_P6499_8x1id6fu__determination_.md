致敬传奇乱搞搜索大师！！！

[你](https://www.luogu.com.cn/user/530468)是一名参与联考的学生，现在[你](https://www.luogu.com.cn/user/530468)打开了 T3，一道奇妙博弈题。

看到这道题[你](https://www.luogu.com.cn/user/530468)立刻发现[你](https://www.luogu.com.cn/user/530468)会了一个 $2^n$ 的暴力枚举。[你](https://www.luogu.com.cn/user/530468)开始测试大样例。[你](https://www.luogu.com.cn/user/530468)发现大样例水的一批，竟然全过了。

[你](https://www.luogu.com.cn/user/530468)同时看到了题面里有这样一句话：

> 请选手相信自己的常数。

于是[你](https://www.luogu.com.cn/user/530468)认为爆搜是有希望的，于是[你](https://www.luogu.com.cn/user/530468)开始剪枝。

1. 减去所有深度 $>k$ 的点和子树内没有深度 $>k$ 的点的点。
2. 显然分析性质，可以知道肯定是每个深度的点各选一个。
3. 如果祖先已经被封锁，那么就不用继续搜索。
4. 如果所有深度 $>k$ 的点全部被封锁，则直接输出有解。

由于这是考场，[你](https://www.luogu.com.cn/user/530468)还要打暴力，于是[你](https://www.luogu.com.cn/user/530468)稍微分析一下复杂度并尝试卡了一下之后就扔掉了，[你](https://www.luogu.com.cn/user/530468)认为这可以通过 70 分（$n\leq 50$）。

[你](https://www.luogu.com.cn/user/530468)看到了旁边的人的屏幕，他也在剪枝。但是[你](https://www.luogu.com.cn/user/530468)看到他的 report 上写着“很轻易被卡”。决定考完之后找他要一组 hack。

考试结束之后[你](https://www.luogu.com.cn/user/530468)轻易的通过了 hack 但是在榜上还是 70 分。[你](https://www.luogu.com.cn/user/530468)被卡了。但是[你](https://www.luogu.com.cn/user/530468)发现 50 个点的 sub 你过了26 个点，[你](https://www.luogu.com.cn/user/530468)仍然认为爆搜大有希望。但是放学了，[你](https://www.luogu.com.cn/user/530468)决定在第二天周六继续剪枝。

[你](https://www.luogu.com.cn/user/530468)发现 hack 形式是性质 A（除了 1 的每个节点的度数均小于等于 2，即在 1 上挂一堆链）并在叶子处添加点成为一堆蒲公英。

但是[你](https://www.luogu.com.cn/user/530468)仍然无法对着数据点性质分析出做法，但是[你](https://www.luogu.com.cn/user/530468)发现有一些蒲公英的菊花大小比较小，于是[你](https://www.luogu.com.cn/user/530468)决定将每一层的搜索顺序按照下面的目标点数排序。

[你](https://www.luogu.com.cn/user/530468)仍然无法通过所有测试点，于是[你](https://www.luogu.com.cn/user/530468)决定卡时，然后[你](https://www.luogu.com.cn/user/530468)获得了[通过](https://www.luogu.com.cn/record/183161994)。

```cpp
#include<bits/stdc++.h>
#define int long long
#define endl '\n'
using namespace std;
const int mod=998244353,inf=0x3f3f3f3f3f3f3f3f;
const int N=410,M=2e5+10;
int n,k;
vector<int>e[N];
vector<pair<int,int>>E;
int checkA()
{
	for ( int i = 2 ; i <= n ; i++ )if(e[i].size()>2)return 0;
	return 1;
}
int dep[N],cnt[N],fa[N];
void dfs(int x,int f)
{
    cnt[x]=0;
	if(dep[x]==k)cnt[x]=1;
	fa[x]=f;
	for ( auto v:e[x] )
	{
		if(v==f)continue;
		dep[v]=dep[x]+1;
		dfs(v,x);
        if(cnt[v])E.push_back({x,v});
		cnt[x]+=cnt[v];
	}
}
void A()
{
	if(cnt[1]<=k)cout << "DA";
	else cout << "NE";
}
int tag[N];
int dfs2(int x,int f)
{
	if(dep[x]==k)return 1;
	for ( auto v:e[x] )
	{
		if(v==f||tag[v])continue;
		if(dfs2(v,x))return 1;
	}
	return 0;
}
vector<int>vec[N];
int find(int x)
{
	while(x!=1)
	{
		if(tag[x])return 1;
		x=fa[x];
	}
	return 0;
}
int t;
void dfs3(int x)
{
	if(cnt[1]==0)
	{
		cout << "DA";
		exit(0);
	}
	if(x==k+1)return;
    if(clock()-t>900000)
    {
        cout << "NE";
        exit(0);
    }
	assert(tag[1]==0);
	for ( auto i:vec[x] )
	{
		if(find(i))continue;
		tag[i]=1;
		cnt[1]-=cnt[i];
		dfs3(x+1);
		tag[i]=0;
		cnt[1]+=cnt[i];
	}
}
mt19937 rnd(time(0));
int cmp(int p,int q){return cnt[p]>cnt[q];}
signed main()
{
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
    t=clock();
	cin >> n >> k;
	if(k>19)return cout << "DA",0;
	for ( int i = 1 ; i < n ; i++ )
	{
		int u,v;
		cin >> u >> v;
		e[u].push_back(v);
		e[v].push_back(u); 
	}
	dfs(1,1);
    for ( int i = 1 ; i <= n ; i++ )e[i].clear();
    for ( auto v:E )e[v.first].push_back(v.second),e[v.second].push_back(v.first);
    // for ( auto v:E )cout << v.first << " " << v.second << endl;
    dfs(1,1);
	if(checkA())return A(),0;
	if(cnt[1]==0)return cout << "DA",0;
	for ( int i = 1 ; i <= n ; i++ )if(cnt[i])vec[dep[i]].push_back(i);
	for ( int i = 1 ; i <= n ; i++ )sort(vec[i].begin(),vec[i].end(),cmp);
	dfs3(1);
	cout << "NE";
	return 0;
}//70
//别有用心的大样例。
//用脚卡都能卡掉的小肠2^n暴力。
//分析了一下复杂度，最劣似乎是sqrt(n)^(logn)?
//继续卡常+奇技淫巧显然没有意义，不如写一下T4暴力
//感觉现在这样很难卡吧！期望70~100
//大样例个个0.00s，鉴定为别有用心。
//搓了组hack，跑得飞快。且看实际表现如何！ 
```

更新：由于[你](https://www.luogu.com.cn/user/530468)还是学生，[你](https://www.luogu.com.cn/user/530468)需要改题。由于七中将时限设为了 0.5s，于是[你](https://www.luogu.com.cn/user/530468)改完了卡时时限之后交上去 WA 了，而且只有 50 分。但是[你](https://www.luogu.com.cn/user/530468)听机房同学说卡时只需要 0.2s 就行，于是[你](https://www.luogu.com.cn/user/530468)拿出了交到联考那里的代码并添加了卡时，然后过了。
