[![](https://img.shields.io/badge/Luogu-P15235-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P15235)

## Solution

很妙很妙的一道题。

首先，偶数个数异或我们先看只有只有两个。$i\oplus j=(i\oplus i+1)\oplus(i+1\oplus i+2)\oplus...(j-1\oplus j)$，而相邻两个数异或十分地有规律。我们假如 $i$ 现在末尾有 $k$ 个 $1$，$i+1$ 就成了末尾有 $k$ 个 $0$，这两个异或起来就是 $k+1$ 个 $1$，这十分地妙！假如没有限制的话，我们可以将任意数量的 $2^k-1$ 两两异或，假如我们有组成 $x$ 组这样的 $k$，然后我们发现每一组 $k$ 都能决定后面的连续一段区间是否要异或（就是一堆 $1$ 如果异或上的话末尾的一段区间全部异或），那方案数就显而易见了：$2^x-1$。

那现在我们来统计一下有多少组这样的 $k$（就是上文所说的符合条件的 $i+1$）。对于 $k\in[0,60]$，需要满足的条件就是末尾有 $k$ 个 $0$，并且还得判断第 $k+1$ 位为 $1$，并且并且这玩意儿满足存在于区间 $(l,r]$。

判断部分可以自己思考，感觉思维量并不高，我这边判断写得有点复杂，不建议看。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
int q,l,r,ans;
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
	cin>>q;
	while(q--){
		cin>>l>>r,l++,ans=0;
		for(int i = 0;i<=60;i++){
			long long s=1ll<<i;
			ans+=((l/s+(l%s>0))*s<=r&&(l/s+(l%s>0))*s%(1ll<<i+1))||((l/s+(l%s>0)+1)*s<=r);
		}
		cout<<(1ll<<ans)-1<<'\n';
	}
	return 0;
}
