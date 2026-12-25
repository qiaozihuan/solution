# P11647 【MX-X8-T6】「TAOI-3」俄罗斯蓝猫

[题目传送门](https://www.luogu.com.cn/problem/P11647)

首先我们的第一反应肯定是先问菊花再问链/环，然而这样你发现除了 $a_0$ ，其他只能知道权值集合而无法配对。

还是考虑先问菊花（$0$ 连向 $1\to n-1$）再问链（从 $1\to n-1$），你发现麻烦之处在于我们不知道链的两端哪个是 $1$，哪个是 $n-1$。于是考虑把 $0$ 也加进链里，这样就可以确定链的开头了，但是 $(0,1)$ 问了两次，怎么办呢？很简单，第一次不问$(0,1)$ 就行了，也没规定必须要 $n-1$ 个对。

现在的流程如下：

+ 确定 $a_0$：方法很多，这里用了一个奇怪的方式，暴力枚举所有 $i,j,k$，取 $ans1_i+ans1_j-ans2_k$ 的众数，即为 $a_0$ 的两倍。这是 $O(n^3\log n)$ 的，但你注意到其出现次数是 $O(n)$ 级别，而其他都是 $O(1)$，所以当一个数出现次数 $>C$ 时就可以停了，期望大概是 $O(n^2\log V)$ 级别。
+ 确定 $a_1,a_2$：此时得到了 $a_2$ 到 $a_{n-1}$ 的集合，枚举所有 $ans2_i$，如果其可以被表示为 $ans1_u+ans1_v-2a_0$，则将 $u,v$ 连边。最终只会剩下 $(0,1)$ 和 $(1,2)$（因为不知道 $a_1$）。找到这两个数之后（记作 $x,y$），我们再枚举所有 $ans1_i$，若有 $x+ans1_i-2a_0=y$ 或 $y+ans1_i-2a_0=x$，则我们就分辨出了这两个数，而且 $ans1_i$ 对应的一定是 $(0,2)$ 的询问。
+ 最后，按照链递推出 $a_3\to a_{n-1}$ 即可。

本做法的缺点：时间复杂度较高，**常数 $C$ 的值需要根据 $n$ 来修改**，而且我不会分析概率。本做法的优点：第一次只需要 $n-2$ 次询问，且基本没有 corner case。

代码：

```cpp
//Date: 2025-01-31 21:32:26
#include<vector>
std::vector<long long> game(int n);
std::vector<long long> ask(std::vector<int> x,std::vector<int> y);
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define P emplace_back
#define CLEAR(a,v) memset(a,(v),sizeof(a))
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
std::vector<long long> game(int n) {
	map<ll,int> vis;map<ll,pair<int,int>> mp;vector<int> p,q,g[505];vector<ll> a,b,ans;
	int flag=0,x=-1,y=-1,z=-1,lst=-1;ans.resize(n);
    rep(i,2,n-1) p.P(0),q.P(i);a=ask(p,q);p.clear(),q.clear();rep(i,1,n-1) p.P(i-1),q.P(i);b=ask(p,q);
	rep(i,0,a.size()-1) if(!flag) rep(j,i+1,a.size()-1) if(!flag) rep(k,0,b.size()-1) if(!flag)
    	{ans[0]=a[i]+a[j]-b[k];if(ans[0]>=0&&ans[0]%2==0&&++vis[ans[0]]>=(n==5?2:3)) flag=1;}
	ans[0]/=2;rep(i,0,a.size()-1) a[i]-=ans[0];rep(i,0,a.size()-1) rep(j,i+1,a.size()-1) mp[a[i]+a[j]]={i,j};
    rep(i,0,b.size()-1) {
        if(!mp.count(b[i])) {if(x==-1) x=i;else y=i;continue;}
        int u=mp[b[i]].first,v=mp[b[i]].second;g[u].P(v),g[v].P(u);
    }
    rep(i,0,a.size()-1) {if(b[x]+a[i]-ans[0]==b[y]) z=i;if(b[y]+a[i]-ans[0]==b[x]) swap(x,y),z=i;}
    ans[1]=b[x]-ans[0],ans[2]=b[y]-ans[1];rep(i,3,n-1) for(int t:g[z]) if(t!=lst) {lst=z,z=t,ans[i]=a[z];break;}
    return ans;
}
```
