首先不是 dp。其次，没办法用 wqs 二分。时间复杂度都是不对的。

怎么考虑？可能是反悔贪心状物。

我们思考 $j\to j+1$ 时答案的增量。

你会发现，要么选一个，要么把一个扔掉，选旁边的两个，然而这样可能会产生冲突。

我们这样设计策略：如果选了 $a_i$，就扔掉 $a_{i-1}$ 和 $a_{i+1}$，并令 $a_i\gets a_{i-1}+a_{i+1}-a_i$，数组重新移位。你发现这样恰好正确地保证了相邻的位置不会同时选。用优先队列维护这个过程，每次选最大的即可。

注意位置 $0$ 和 $n+1$ 不能被选，代码中需要通过一些边界条件的合理处理避免这一点。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define pii pair<int,int>
#define fir first
#define sec second
#define rep(x,y,z) for(int x=y;x<=z;x++)
const int N=2e5+7;
int n,a[N],pre[N],vis[N],lst[N];
priority_queue<pii> q;
int ans=0;
signed main()
{
	cin>>n;
	rep(i,1,n) cin>>a[i];
	pre[0]=0,pre[n+1]=n+1;
	a[0]=a[n+1]=-1e18;
	rep(i,1,n) pre[i]=i-1,lst[i]=i+1;
	rep(i,1,n) q.push({a[i],i});
	rep(round,1,(n+1)/2){
		while(q.size()){
			pii tmp=q.top();q.pop();
			if(vis[tmp.sec]);
			else{
				q.push(tmp);
				break;
			}
		}
		pii tmp=q.top();q.pop();
		int val=tmp.fir,i=tmp.sec;
//		cout<<val<<" "<<i<<"\n";
		ans+=val;
		a[i]=a[pre[i]]+a[lst[i]]-a[i];
		vis[pre[i]]=vis[lst[i]]=1;
		a[pre[i]]=a[lst[i]]=0;
		lst[pre[pre[i]]]=i,pre[lst[lst[i]]]=i;
		pre[i]=pre[pre[i]],lst[i]=lst[lst[i]];
		q.push({a[i],i});
		cout<<ans<<"\n";
	}
	return 0;
}
```
