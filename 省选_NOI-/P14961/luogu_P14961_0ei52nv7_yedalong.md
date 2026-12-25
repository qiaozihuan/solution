[![](https://img.shields.io/badge/Luogu-P14961-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P14961)

小呆瓜场上没瞪出来。。

## Solution

将 $a$ 做完查分以后，设 $b_i=a_i\oplus a_{i+1}$。将 $a_i=a_{i-1}\oplus a_i\oplus a_{i+1}$ 即为交换 $b_{i-1}$ 和 $b_i$，证明是简单的。

那么我们就可以对 $b$ 进行重组。重组后的 $a_i=a_1\oplus b_1\oplus a_2⋯\oplus b_{i-1}$。

这时候考虑如何让 $a$ 单调不减。最高位相同的两个 $b$ 放一起会导致消掉。因此中间需要插入一些最高位高于这两个，并且那个插入的数的那一位为 $1$ 的才有救。

仔细思考一下，发现可以使用桶维护，最高位产生 $-1$ 的贡献，非最高位为 $1$ 能够给其他的最高位提供帮助，产生 $1$ 的贡献。如果桶里面累计为负数，那就废了。

具体实践细节可参考代码。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
#define int long long
int T,n,a[500005],t[61];
bool flag;
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>T;
	while(T--){
		cin>>n,flag=1;
		for(int i = 1;i<=n;i++) cin>>a[i];
		for(int i = 0;i<60;i++)
			if(a[1]&(1ll<<i)) t[i]=0;
			else t[i]=1;
		for(int i = 1;i<n;i++) a[i]^=a[i+1];
		sort(a+1,a+n);
		for(int i = 1;i<n;i++)
			for(int j = 0;j<60;j++)
				if(a[i]==(1ll<<j)) t[j]--;
				else if(a[i]&(1ll<<j)) t[j]++,a[i]-=(1ll<<j);
		for(int i = 0;i<60;i++) if(t[i]<0) flag=0;
		if(flag) cout<<"YES\n";
		else cout<<"NO\n";
	}
	return 0;
}
