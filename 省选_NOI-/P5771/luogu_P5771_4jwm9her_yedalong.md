太久没写题解了。赶紧写一篇。

这道题目就是说要选一个最大的集合，使得该集合内任意两个数相加的和都是非质数。显然是最大独立集的，我们把两个数相加为质数看成一个限制关系，一个在另一个就不能在，将其连边，然后我们求的就是这张图的最大独立集。

然后呢？一般图的最大独立集？这里建出来的图一定是二分图，简单证明一下：大于 $2$ 的质数 $p=a+b$，其中 $a$ 和 $b$ 一定是一个奇数一个偶数。于是二分图的左部点是奇数，右部点是偶数，就可以了。然后等于 $2$ 怎么办呢？注意到一个最大独立集中不会出现两个 $1$，把多余的 $1$ 扔了就可以。

实现的话是可以使用匈牙利的，由于本题的图边数较多，所以会被卡，稍微优化一下就可以。实在不行也可以使用网络流，这里不多说。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
int n,a[3005],match[3005],ans,sum;
bool pd[3005],flag,is_prime[200005];
vector<int> edge[3005];
vector<int> prime;
bool dfs(int now){
	if(pd[now]) return 0;
	pd[now]=1;
	for(auto to:edge[now])
		if(!match[to]||dfs(match[to])){
			match[to]=now;
			return 1;
		}
	return 0;
}
int main(){
	cin>>n;
    for(int i = 2;i<=2e5;i++){
        if(!is_prime[i]) prime.push_back(i);
        for(auto p:prime){
            if(i*p>2e5) break;
            is_prime[i*p]=1;
            if(i%p==0) break;
        }
    }
	for(int i = 1;i<=n;i++) cin>>a[i];
	for(int i = 1;i<=n;i++)
		if(a[i]==1&&!flag) flag=1;
		else if(a[i]==1) a[i]=-1e9,sum++;
	for(int i = 1;i<=n;i++)
		if(a[i]%2)
			for(int j = 1;j<=n;j++)
				if(a[j]%2==0&&a[j]!=-1e9&&!is_prime[a[i]+a[j]])
					edge[i].push_back(j);
	for(int i = 1;i<=n;i++)
		if(a[i]%2&&!match[i])
			memset(pd,0,sizeof pd),
			ans+=dfs(i);
	cout<<n-ans-sum;
	return 0;
}
