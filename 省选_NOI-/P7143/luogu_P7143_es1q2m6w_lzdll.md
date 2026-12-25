由于 $n\le 10^{18}$，我们考虑分治。

首先，对于一个区间，如果只考虑它内部的贡献，那么这个贡献就与区间所在的位置无关，只与区间长度有关。然后显然线段树区间长度的种类数是 $\log n$ 级别的，所以使用记忆化。

---
然后我们考虑这个贡献怎么算，假设 $S_n$ 表示长度为 $n$ 的区间的答案。假设 $mid=\left[ \dfrac{n}{2} \right]$，则 $[1,n]$ 的区间会被分成 $[1,mid]$ 和 $[mid+1,n]$ 两部分。首先 $S_n$ 要加上左右儿子各自内部的贡献，即 $S_{mid}+S_{n-mid}$。

然后计算中间的贡献。这个地方直接算不好算，我们考虑再设计 $f_n$ 表示长度为 $n$ 的区间，所有前缀的贡献和。$g_n$ 表示表示长度为 $n$ 的区间，所有后缀的贡献和。

这样一来 $S_n$ 就好算了。

$$S_n=S_{mid}+S_{n-mid}+g_{mid}\times (n-mid)+f_{n-mid}\times mid-1$$

解释一下。$S_{mid}+S_{n-mid}$ 表示儿子内部的贡献。

然后对于跨左右的，我们考虑拆贡献。既然跨左右了，那么左边的一定是一段后缀，然后左区间每一段后缀贡献 $n-mid$ 次。右区间同理，一定选前缀，每一段前缀贡献 $mid$ 次。

由于一整个区间的情况被左右都算了一次，所以减一。

---

然后我们考虑 $f_n$ 和 $g_n$ 怎么算。以 $f_n$ 为例，首先要加上 $f_{mid}$，然后加上跨左右的，这些一定包含整个左区间，使用一条线段就能覆盖。然后跨左右的一共有 $n-mid$ 个，所以加上 $f_{n-mid}+n-mid$。最后再减一，因为整个区间只需要一条线段就能覆盖。

也就是：

$$f_n=f_{mid}+f_{n-mid}+n-mid-1$$

求 $g_n$ 同理，这里不过多赘述，直接给出公式：

$$g_n=g_{mid}+g_{n-mid}+mid-1$$

对于边界情况 $n=1$，显然有 $f_1=g_1=s_1=1$。

---
然后就做完了，这道题取模较多。我使用 `__int128`，既方便又不容易因为溢出而出错。
## 代码
```cpp
#include<bits/stdc++.h>
#define int __int128
using namespace std;
inline int read() {
	int x=0,y=1;
	char c=getchar();
	while(c<'0'||c>'9') {
		if(c=='-') y=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9') {
		x=(x<<3)+(x<<1)+(c^'0');
		c=getchar();
	}
	return x*y;
}
void write(int x){
	if(x>9)write(x/10);
	putchar(x%10+'0');
}
const int mod=1000000007;
struct node {
	int f,g,s;
};
map<int,node>mp;
void dfs(int n) {
	if(mp[n].s)return ;
	int mid=n>>1;
	dfs(mid),dfs(n-mid);
	mp[n].s=(mp[mid].s+mp[n-mid].s+mp[mid].g*(n-mid)%mod+mp[n-mid].f*mid%mod-1+mod)%mod;
	mp[n].f=((mp[mid].f+mp[n-mid].f+n-mid-1)%mod+mod)%mod;
	mp[n].g=((mp[mid].g+mp[n-mid].g+mid-1)%mod+mod)%mod;
}
signed main() {
	mp[1]= {1,1,1};
	int T=read();
	while(T--) {
		int n=read();
		dfs(n);
		write(mp[n].s);
		putchar('\n'); 
	}
	return 0;
}
```
