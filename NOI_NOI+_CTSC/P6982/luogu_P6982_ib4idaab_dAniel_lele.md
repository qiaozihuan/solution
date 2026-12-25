假设我们现在已经获得了一个串 $Q'$ 使得回答为 $\frac n2$，下面该如何求。

考虑每次翻转两个位置 $i,j$，看能得到什么。

如果 $i$ 和 $j$ 两个位置在 $Q'$ 和 $S$ 中都相同/不同，那么改完了一定不会得到 $\frac n2$。如果两者中恰有一个相同，那么一定会得到 $\frac n2$。

于是，我们询问所有 $i,i+1$，即可得到哪些位置状态是相同的。设为两个集合 $V_1,V_2$，尝试两次，每次翻转其中一个集合中的位置，必有一次是正确的。

现在考虑如何得到一个串 $Q'$。

我们声称，随机大约 $400$ 次即可。

一个串的返回值是 $\frac n2$ 的概率为 $\frac{\binom n{\frac n2}}{2^n}$，在 $n=1000$ 时大约是 $0.0252$。随机 $400$ 次均为得到返回值为 $\frac n2$ 的串的概率大约为 $(1-0.0252)^{400}$ 大约是 $3\times10^{-5}$，足以通过。

当然，随机化是一个令人难受的东西，有一种 $2n$ 次询问的比较正经的做法。考虑询问在 $00\dots0$ 将一个前缀修改为 $1$ 的所有串，容易证明必有一个使得和 $S$ 有恰好 $\frac n2$ 位相同。当然，在本题中这无法通过。

```cpp
#include <bits/stdc++.h>
using namespace std;
mt19937 rng(time(0));
int tmp[1000005];
int rel[1000005];
signed main(){
	int n; cin>>n;
	int cnt=0;
	while(1){
		for(int j=1;j<=n;j++) cout<<(tmp[j]=(rng()&1));
		cout<<endl; fflush(stdout);
		int ret; cin>>ret;
		cnt++;
		if(ret==n) exit(0);
		if(ret==n/2) break;
		if(cnt==500){
			exit(2);
		}
	}
	for(int i=1;i<n;i++){
		for(int j=1;j<=n;j++){
			if(j==i||j==i+1) cout<<(tmp[j]^1);
			else cout<<tmp[j];
		}
		cout<<endl; fflush(stdout);
		cin>>rel[i];
		if(rel[i]==n) exit(0);
		rel[i]/=(n/2);
	}
	{
		int now=0;
		for(int i=1;i<=n;i++){
			cout<<(tmp[i]^now);
			now^=rel[i];
		}
		cout<<endl; fflush(stdout);
		int ret; cin>>ret;
		if(ret==n) exit(0);
	}
	{
		int now=1;
		for(int i=1;i<=n;i++){
			cout<<(tmp[i]^now);
			now^=rel[i];
		}
		cout<<endl; fflush(stdout);
		int ret; cin>>ret;
		if(ret==n) exit(0);
	}
	return 0;
}
```
