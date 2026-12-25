[灵感来源](https://pjudge.ac/problem/21807)。

考虑将 $a_i \leftarrow a_i - i \cdot d$，这样问题就变成了，每次操作能把 $a_i$ 加减 $1$，求最少操作次数使得 $a$ 单调递增。这是 [slope trick 典题](https://www.luogu.com.cn/problem/CF713C)。

代码如下：


```cpp
#include <iostream>
#include <algorithm>
#include <vector>
#include <queue>
#define lb(x) (x&-x)
using namespace std;
using ll =long long;
using pii=pair<int,int>;
const int N=1e6+5;
int n,T; ll d,a[N],ans; priority_queue<ll>q;
int main(){
	scanf("%d%lld",&n,&d),ans=0;
	for(int i=1;i<=n;i++)
		scanf("%lld",a+i),a[i]-=(i-1)*d;
	scanf("%d",&T);
	for(int i=1;i<=n;i++){
		ll x=a[i]; q.push(x);
		if(q.top()>x)
			ans+=q.top()-x,q.push(x),q.pop();
		if(!T) printf("%lld\n",ans);
	}
	if(T) printf("%lld\n",ans);
	return 0;
}
```
