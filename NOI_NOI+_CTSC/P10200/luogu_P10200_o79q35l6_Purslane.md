# Solution

楼下小朋友太没有素质了，干扰我想题目。

大概在若干年前我还打 ABC 的时候见到了这么一个结论：$\min\{a \oplus b,b \oplus c\} \le a \oplus c$。枚举 $a$ 和 $c$ 第一个不同的位很容易证明。所以这道题只需要保证两个集合分别排序之后，相邻两个数的异或和满足要求即可。

那么考虑把所有数从小到大排序，依次枚举每一个数分别在哪个集合之中。

设 $f_{u,v}$ 为当前枚举到了第 $u$ 个数且第 $u$ 个数被放到了第一个集合之中，上一个被放入另一个集合的数的下标为 $v$ 的方案数。$g_{u,v}$ 对称定义。

考虑在 $f_{u,v}$ 的基础上加入 $a_{u+1}$。如果 $a_u \oplus a_{u+1} \ge k_1$，那么 $u+1$ 就可以放入第一个集合。如果 $a_v \oplus a_{u+1} \ge k_2$，那么 $u+1$ 就可以放入第二个集合。前者转移到 $f_{u+1,v}$，后者转移到 $g_{u+1,u}$。

那么其实很明确了：如果 $a_u \oplus a_{u+1} \ge k_1$，我们就给第一个数组全体保留原样放到 $f_{u+1,v}$ 中；然后找到所有满足 $a_v \oplus a_{u+1} \ge k_2$ 的 $v$ 并对 $f_{u,v}$ 求和加入 $g_{u+1,u}$。得到了 $O(n^2)$ 的算法，简单粗暴。

发现需要优化的其实是第二部分。考虑 Trie 树其实很容易统计这个东西。那么就在 Trie 树上完成动态加点和子树求和即可。（特别地，当 $a_u \oplus a_{u+1} < k_1$ 时，直接把这棵树删了。从势能分析的角度来看，复杂度正确且合理。）

特别地，每次要特判当前加入的数是这个集合第一个放入的数的情况。不是很能理解为什么满足了所有数互不相等。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=2e5+10,MOD=1e9+7;
int n;ll a[MAXN],k1,k2;
namespace DS {
	int tot; queue<int> bin;
	struct Node {int s[2],sum;}t[MAXN*120];
	int get_node(void) {
		int ans;
		if(!bin.empty()) ans=bin.front(),bin.pop(); 
		else ans=++tot;
		return t[ans]={0,0,0},ans;
	}
	void insert(ll id,int val,int rt) {
		if(!val) return ;int u=rt;
		roff(i,59,0) {
			int op=!!(id&(1ll<<i));
			if(!t[u].s[op]) t[u].s[op]=get_node();
			t[u].sum=(t[u].sum+val)%MOD,u=t[u].s[op];
		}
		t[u].sum=(t[u].sum+val)%MOD;
		return ;
	}
	int calc_sum(ll id,ll u,int rt) { //求所有和 id 异或起来大于等于 u 的位置的和 
		int ans=0,v=rt;
		roff(i,59,0) {
			int _u=!!(u&(1ll<<i)),_id=!!(id&(1ll<<i));
			if(_u==0) ans=(ans+t[t[v].s[_id^1]].sum)%MOD;
			if(t[v].s[_id^_u]) v=t[v].s[_id^_u];
			else return ans;
		}
		ans=(ans+t[v].sum)%MOD;
		return ans;
	}
	void del(int u) {
		if(t[u].s[0]) bin.push(t[u].s[0]),del(t[u].s[0]);
		if(t[u].s[1]) bin.push(t[u].s[1]),del(t[u].s[1]);
		return t[u]={0,0,0},void();
	}
};
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>k1>>k2; ffor(i,1,n) cin>>a[i];
	sort(a+1,a+n+1);
	ll tmp=LONG_LONG_MAX;int rt1=DS::get_node(),rt2=DS::get_node();
	ffor(i,2,n) {
		int _g=DS::calc_sum(a[i],k2,rt1),_f=DS::calc_sum(a[i],k1,rt2);
		if(tmp>=k1) _g=(_g+1)%MOD;
		if(tmp>=k2) _f=(_f+1)%MOD;
		if((a[i-1]^a[i])<k1) DS::del(rt1);
		if((a[i-1]^a[i])<k2) DS::del(rt2);
		DS::insert(a[i-1],_f,rt1),DS::insert(a[i-1],_g,rt2);
		tmp=min(tmp,a[i]^a[i-1]);
	}
	int ans=(DS::t[rt1].sum+DS::t[rt2].sum)%MOD;
	cout<<ans;
	return 0;
}
//還記得你說家是唯一的城堡 隨著稻香河流依舊奔跑 微微笑 小時候的夢我知道
```

AHOI 2024 RP++！
