# 题目

[题目传送门](https://www.luogu.com.cn/problem/P3472)

总结一下，就是说有一些人用枪互相指着（每个人只能指一个人），在不知道开枪顺序的情况下（如果人已经死了便不能开枪），能最多死几人，最少几人。

# 方法

这道题就是贪心，我借鉴了一下楼上几位的题解才写出来的。

正向算有多少死亡有点难，没想到，但正难反易，便换个思路，算最大活着和最少活着的人数。用 $\max x$ 和 $\min x$ 来统计这两个值。然后建图后可发现这是个基环树森林，然后按下面的步骤即可。

![](https://cdn.luogu.com.cn/upload/image_hosting/h3nslen4.png)

我们定义：$to[i]$ 为被 $i$ 指的一条边，即 $i$ 瞄准 $to[i]$ 便可以算出每个人被多少个人瞄着，这时我们可以发现入度为 $0$ 的点肯定是不会死的，因为没有人瞄准他，所以被他指的人是必死的。而被入度为 $0$ 的点指着的点的指着的点是可死可不死的。所以在这里最多活着的人的人数加加。这是我们考虑使用队列以维护序列。挨个处理每个入度为 $0$ 的数，待到没有入度为 $0$ 的点。

当然有特殊情况，如果图中有环，那么这个环里面最多死一半的人，最少死一个人，判断这是不是个环很简单。只要这个点处于可死可不死的状态，且一串都是，则该连通块构成一个环。值得注意的是只有环的边大于 $1$ 的时候，它才是一个普通环。

最后直接输出人数减算出的 $\max x$ 和 $\min x$ 即可。

# AC 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int to[1000001];
int r[1000001];
int flag[1000001];
int undie[1000001];
int minn=0,maxx=0;
queue<int> q;
signed main(){
	int n;
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>to[i];
		r[to[i]]++;
	}
	for(int i=1;i<=n;i++){
		if(r[i]==0){
			minn++;
			maxx++;
			q.push(i);
		}
	}
	while(!q.empty()){
		int x=q.front();
		q.pop();
		if(flag[to[x]]==1) continue;
		flag[to[x]]=1;
		r[to[to[x]]]--;
		undie[to[to[x]]]=1;
		if(r[to[to[x]]]==0){
			maxx++;
			q.push(to[to[x]]);
		}
	}
	for(int i=1;i<=n;i++){
		if(flag[i]==0&&r[i]!=0){
			int len=0,pd=0;
			for(int j=i;flag[j]==0;j=to[j]){
				len++;
				pd+=undie[j];
				flag[j]=1;
			}
			if(!pd&&len>1){
				minn++;
				
			}
			maxx+=len/2;
		}
		
	}
	cout<<n-maxx<<" "<<n-minn;
	return 0;
}
```
