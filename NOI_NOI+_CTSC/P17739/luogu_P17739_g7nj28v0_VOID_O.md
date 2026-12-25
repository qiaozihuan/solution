## 思路

虽然是博弈论题，感觉还是更加考验贪心和状态设计的基本功而不是常见博弈题考察的转移局面。

在删完之后的做法是简单的，Bob 一定会去选最大值，而 Alice 唯一能对这个结果造成影响的策略是选掉这个最大值，从而令 Bob 选次大值。若 Alice 选择不对这个结果造成影响，则一定会选自己的最大值。因为 Alice 先手，最终的结果一定是这两种方案中 $a_j-b_k$ 最大的。

接下来考虑怎么删点。考虑从大往小一个个删。发现当前状态若想要出现改变则一定是在前一个状态的基础上删掉 Alice 的选点。分类讨论可得：删除 Bob 选点一定变劣，删除 Alice 选点可能变优可能变劣，删除其他点一定不变。

而若想令一个点成为 Alice 的选点，一定会把前面状态中 Alice 的所有选点都删除。所以不妨考虑 `dp`，令 $f[i]$ 表示删了 $i$ 个点每个都是 Alice 选点得到的答案，而真实答案则是 $f[i]$ 的**前缀最小值**。设最小值的位置是 $j$，则 $j$ 后面的删点可以认为随便删了些什么使得当前两人选点方式与 $f[j]$ 相同。

## 代码

动态规划只是这里方便理解的说法，并不需要真的写出来。

```cpp
#include<bits/stdc++.h>
#define int long long
#define pii pair<int,int>
#define F first
#define S second
using namespace std;
const int N=3e5+17;
int n,a[N],b[N];
set<pii > s[2];
pii now(){
    int x=s[0].rbegin()->S,y=s[1].rbegin()->S;
    if(x==y){//两个相等则A取最大B取次大 
    	return{x,a[x]-next(s[1].rbegin())->F};
	}
    int ax=a[x]-b[y];
	int by=a[y]-next(s[1].rbegin())->F;
    if(ax>=by) return {x,ax};
	else return {y,by};
}
signed main(){
    cin >> n;
    for(int i=1;i<=n;i++){
    	cin >> a[i] >> b[i];
		s[0].insert({a[i],i});
		s[1].insert({b[i],i});
	}pii res=now();
    int ans=res.second,pos=res.first;
    for(int i=0;i<=n-2;i++){
        cout << ans << '\n';
        s[0].erase({a[pos],pos});
		s[1].erase({b[pos],pos});
        res=now();
        ans=min(ans,res.S);
		pos=res.F;
    }
    return 0;
}
