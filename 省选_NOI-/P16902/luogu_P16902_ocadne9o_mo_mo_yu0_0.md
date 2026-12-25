这里是线性做法，无递归。

正着做就是单调栈模板题，我们考虑单调栈。

显然每个点维护第一个小于他的 $l,r$，那么 $b_i=(i-l_i)\times (r_i-i)$。假设我们已知 $l,r$，那么直接建图 dp 做完了。所以考虑怎么求。

结论是，这个 $l,r$ 是固定的。一定可以构造出来。

怎么做，我们考虑从前到后扫描线。先做排列的 subtask，那么 $l_1=0$，我们归纳出 $l_i$ 已知这一条件即可。除一下就可以算出 $r$ 了。

如何归纳呢，考虑 $i,r_i$，我们把 $(i,r_i)$ 这一段的 $l$ 变成 $i$。列一下大小关系就是对的。这样的话排列做完了，搭配暴力可以获得 $60$。

考虑为什么这个东西不能重复，发现重复后有 $a\le b,b\le a$ 同时满足的情况。

发现此时贪心最多往前多跑一个 $l$，那么 $l,r$ 确定了，直接 check 即可。代码如下。

```c++
#include<bits/stdc++.h>
#define int long long
#define pll pair<int,int>
using namespace std;

namespace Firefly{

	int n;
	const int N=5e6+10;
	int d[N];
	int a[N],ans[N],l[N],r[N];
	pll stk[N];int top;
	vector<int>g[N];
	void main(){
		cin>>n;
		for(int i=1;i<=n;i++)cin>>a[i];
		stk[++top]={n+1,0};
		for(int i=1;i<=n;i++){
			while(stk[top].first<i)--top;
			if(top==1)l[i]=stk[top].second;
			else if((i-l[stk[top].second])*(r[stk[top].second]-i)==a[i])l[i]=l[stk[top].second];
			else l[i]=stk[top].second;
			int ldis=i-l[i];
			r[i]=i+a[i]/ldis;
			stk[++top]={r[i]-1,i};
		}
		for(int i=1;i<=n;i++)g[l[i]].push_back(i),g[r[i]].push_back(i),d[i]+=2;
		queue<int>q;
		q.push(0);q.push(n+1);
		while(!q.empty()){
			int x=q.front();q.pop();
			for(int i:g[x]){
				ans[i]=max(ans[i],ans[x]+1);
				--d[i];
				if(!d[i])q.push(i);
			}
		}
		for(int i=1;i<=n;i++)cout<<ans[i]<<' ';
		
	}
}

signed main(){
//	freopen("melborp.in","r",stdin);
//	freopen("melborp.out","w",stdout); 
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);

	Firefly::main();
	return 0;
}
```
