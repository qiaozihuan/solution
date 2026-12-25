有点神秘的玩意，原题是 https://www.luogu.com.cn/problem/P10920。

首先做一个转换，就是对于一个长度为 $2p$ 的合法部分，我们要求的是有连续的 $p$ 个满足 $a_i=a_{i+p}$，我们记录 $bad_i$ 表示 $a_i$ 不等于 $a_{i+p}$ 且二者都不为 $?$，如果说这个条件为真，那么 $bad_i$ 就等于 $1$，否则为 $0$。

那么我们现在就是转换成了求连续的 $p$ 个 $0$。

$n^2$ 是好做的，但是考虑如何优化的问题，你会发现好像没有其他的办法优化了，只能上 bitset 了。

具体来说，我们考虑一次性处理 64 位，假设说我们现在枚举 $p$，然后考虑枚举起点。因为我们只需要求到连续的 $p$ 个 $0$ 即可，也就是说，并不需要关心我这个具体取得是哪一部分，我们只需要关心 $bad$ 前后得取值即可。

考虑枚举起点 $i$，当然这里是在一次性处理 $64$ 位的前提下的。当前的这个第 $i$ 位是一个完整的 $64$ 位，但是他所对应的后面的 $64$ 不一定是完整的，比如说我们当前的 $p=200$，那么对于当前枚举的 $i=1$ 的情况，他的区间是 $1\sim 64$，然后对应的部分应该是 $201\sim 264$，但是这个就不是刚好卡在一个完整的 $64$ 位里面，这个是要从 $193 \sim 256$ 中取出一部分，然后从 $257\sim 320$ 取出一部分。也就是说这个是拼接的。

我们考虑把这个拼接的处理出来即可。

那么现在的关键的问题就是怎么处理这个 $bad$，感觉上的话肯定是是要分开处理，就是对于满足 $a_i=0$ 和 $a_i=1$ 的分开处理。我们不妨用数组 A 来表示 $a_i=0$ 的情况，即 $a_i=0$ 那么 $A_i=1$，数组 B 用于处理 $a_i=1$ 的情况。

那么 $bad_i$ 就可以表示成 $(A_i \& B_{i+p})|(B_i \& A_{i+p})$，放到 $64$ 位上是一样的。

然后就是考虑如何求答案的问题。我们现在已经处理出来了当前 $64$ 位的 $bad$，我们记录 $cnt$ 表示前面的可以合并过来的答案，也就是上一个的 $bad$ 的末尾的部分。

考虑怎么处理这个的末尾和开头 $0$ 的个数，可以用 `__builtin_ctzll` 获取开头的 $0$ 的个数，`__builtin_clzll` 获取末尾的 $0$ 的个数。然后用当前的 $cnt$ 加上开头的 $0$ 的个数，然后得到新的答案和 $p$ 进行比较，然后直接把 $cnt$ 替换成当前的末尾的 $0$ 的个数，用于处理下一次即可。

然后一个小的说明，就是为什么我们不会去计算 $bad$ 中间的部分，这是因为，如果说中间的部分的满足条件，那么就说明当前的 $p$ 是小于等于 $64$ 的，那么对于这种情况，我们会去直接暴力找，而不用前面的这种优化方式。

我们记录 $w=64$，那么时间复杂度就是是 $\cal O({n^2}/{w}+wn)$ 的。

:::info[Code]

```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
using ull=unsigned long long;

namespace yixing{
	inline int solve(const string &s){
		int n=s.size(),W=(n+63)>>6;
		vector<ull> a(W+2),b(W+2);	
		for (int i=0;i<n;i++){
			if (s[i]=='0')a[i>>6]|=1ull<<(i&63);
			if (s[i]=='1')b[i>>6]|=1ull<<(i&63);
		}
		for (int p=n/2;p>=1;p--){
			if (p<64){
				int cnt=0;
				for (int i=0;i+p<n;i++){
					if (s[i]!='?'&&s[i+p]!='?'&&s[i]!=s[i+p])cnt=0;
					else if (++cnt>=p)return p;
				}
				continue;
			}
			int len=n-p,off=p>>6,sh=p&63,cnt=0;
			bool ok=false;
			for (int j=0;j<(len+63)/64;j++){	
				ull x,y;
				if (sh){
					x=(a[j+off]>>sh)|(a[j+off+1]<<(64-sh));
					y=(b[j+off]>>sh)|(b[j+off+1]<<(64-sh));
				}else x=a[j+off],y=b[j+off];
				ull bad=(a[j]&y)|(b[j]&x);
				int rem=len-(j<<6);
				if (rem<64)bad|=(~0ull)<<rem;
				if (!bad){
					cnt+=64;
					if (cnt>=p){ok=true;break;}
				}else{
					if (cnt+__builtin_ctzll(bad)>=p){ok=true;break;}
					cnt=__builtin_clzll(bad);
				}
			}
			if (ok)return p;
		}
		return 0;
	}
	inline void Main(){
		int n;string s;
		cin>>n>>s;
		cout<<solve(s)<<'\n';
	}
}

int main(){
	freopen("beads.in","r",stdin);
	freopen("beads.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int T;cin>>T;
	while (T--)yixing::Main();
	return 0;
}
```

:::
