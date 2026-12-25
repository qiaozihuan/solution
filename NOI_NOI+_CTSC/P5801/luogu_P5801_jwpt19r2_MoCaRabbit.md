随机跳题跳到的，可能是题做少了，所以觉得这道题挺妙的。

这道题的博弈不好用 SG 函数来描述，所以一定有一些关键结论或性质。

然后想破脑袋都想不出这是什么结论，~~看了眼题解就知道了~~。

一个图没有完美匹配，那么先手必胜，否则后手必胜。

证明：如果一个图有完美匹配，那么每次后手跳到与之对应的匹配点，就能获胜，否则先手可以选择那唯一一个没有被匹配的点，转化为以上情况。

于是我们对这些跳跃关系做匹配就行了。

可以树形 dp 记录一个子树里有多少个非匹配点，然后转移时可以使其与某子树的根节点匹配，或者根节点匹配不了两种情况转移。

代码很简单，思维难度我觉得有紫。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int n;
int head[100010],to[200010],nxt[200010],tot;
inline void add(int u,int v){
	to[++tot]=v;
	nxt[tot]=head[u];
	head[u]=tot;
}
int dp[100010];
inline void dfs(int x,int fa){
	for(int i=head[x];i;i=nxt[i]){
		if(to[i]==fa) continue;
		dfs(to[i],x);
		dp[x]+=dp[to[i]];
	}
	if(dp[x]>0) dp[x]--;//与 x 匹配 
	else dp[x]=1;
}
signed main() {
	cin>>n;
	for(int i=1;i<n;i++){
		int u,v;
		cin>>u>>v;
		add(u,v),add(v,u);
	}
	dfs(1,0);
	cout<<(dp[1] ? "Alice" : "Bob");
	return 0;
}
```
