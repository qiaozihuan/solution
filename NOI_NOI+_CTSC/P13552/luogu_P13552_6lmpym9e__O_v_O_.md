啊还挺简单。题目挺好的。

下文用 $\&$ 表示按位与。

首先，看到题目中 $1$ 操作出现的次数是用 $n-k$ 来表示的而不是一个变量，所以能猜一手先用 $1$ 再用 $2$，因为这样就等价于划分为 $k$ 个集合使得这些集合的数的与和之和最大，看上去好看些，证明在最后面。

然后感觉 dp 没前途，继续感性理解，我们可以从高到低来贪心。

于是我们来从高往低枚举位 $2^i$，假如有 $cnt$ 个这位是 $1$ 的数，那么假如 $cnt<k$，那么就可以把每个这位为 $1$ 的数给单独划分在一个集合。否则 $cnt\ge k$，那么只能先合并所有的这位为 $0$ 的数，接着等之后再进行决策。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=1e6+5;
int n,k,a[N],ans;
void solve(){
	cin>>n>>k;
	for(int i=1;i<=n;i++) cin>>a[i];
	vector<int> b;ans=0;
	for(int i=1;i<=n;i++) b.push_back(a[i]);
	for(int i=29;i>=0;i--){
		int cnt=0;
		for(int j=0;j<b.size();j++){
			if(b[j]&(1<<i)) cnt++;
		}
		if(cnt>=k){
			vector<int> t;
			int num=(1ll<<31)-1;ans+=(1<<i)*(k-1);
			for(int j=0;j<b.size();j++){
				if((b[j]&(1<<i))==0) num&=b[j];
				else t.push_back(b[j]-(1<<i));
			}
			if(num!=(1ll<<31)-1) t.push_back(num);
			else ans+=(1<<i);
			b=t;
		}
		else{
			vector<int> t;
			for(int j=0;j<b.size();j++){
				if((b[j]&(1<<i))==0) t.push_back(b[j]);
				else k--,ans+=b[j];
			}
			b=t;
		}
	}
	for(int i:b) ans+=i;
	cout<<ans<<endl;
}

signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	int T;cin>>T;while(T--) solve();
	return 0;
}
```
:::

::::info[关于做法的正确性]{open}
:::info[为什么要先用 $1$ 再用 $2$]
调整法，注意到 $A\& B+C \ge (A+B)\&C$，前面的柿子绝对 $\ge C$，后面的柿子绝对 $\le C$。
:::
:::info[为什么这样划分是正确的]
注意到 ：

- $1\& 0=0$，浪费一个 $1$。
- $1\& 1=1$，浪费一个 $1$。
- $0\& 0=0$，没浪费。

因此 $cnt>k$ 时我们想要让这位和最大，绝对是要把 $0$ 全部合一起。
:::
::::
