## 思路
令 $S(x,y)$ 表示选择 $(x,y)$ 后翻转的点集。\
我们对每个格子赋权值 $g_{x,y}$ 使得 $\bigoplus_{(a,b)\in S(x,y)} g_{a,b}=1$。\
根据 SG 函数，全局胜负只取决于每个黑格权值异或和。

考虑单个黑格。\
设 $p_{x,y}$ 是 $g$ 的二维前缀异或。\
当 $x \le y$ 时，$S(x,y)$ 是一个 $x \cdot x$ 的正方形，所以 $p_{x,y} \oplus p_{x,y-x} = 1$。\
同理，当 $x > y$ 时，有 $p_{x,y} \oplus p_{x-y,y}=1$。

这个东西就是欧几里得减法，所以 $p_{x,y}$ 就是欧几里得减法将 $x,y$ 见到 $0$ 的步数的奇偶，也就是辗转相除法所有商之和的奇偶。\
所以我们就可以 $O(\log V)$ 计算单个 $p$，然后进行一次二维差分即可得到 $g_{x,y}$。

时间复杂度 $O(n \log V)$。
:::success[代码]
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int ep(int a,int b){
	int res=0,c;
	while(a&&b){
		if(a<b) swap(a,b);
		c=a/b;
		res^=(c&1);
		a%=b;
	}
	return res;
}
int T,n,ans,x,y;
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	T=1;
	while(T--){
		cin >> n;
		ans=0;
		while(n--){
			cin >> x >> y;
			ans^=ep(x,y)^ep(x-1,y)^ep(x,y-1)^ep(x-1,y-1);
		}
		cout << (ans?"FIRST\n":"SECOND\n");
	}
	return 0;
}
```

:::
