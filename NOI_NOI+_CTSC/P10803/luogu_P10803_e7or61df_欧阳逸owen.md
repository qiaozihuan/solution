## 题意简述

有 $n$ 行文本，第 $i$ 行有 $l_i+1$ 个光标列，编号 $1\sim l_i+1$。第 $1$ 列在行首，第 $l_i+1$ 列在行尾。

- 左右键：在同一行内正常移动；
- 行首按左键：跳到上一行行尾；行尾按右键：跳到下一行行首；
- 上下键：列不变地换行，若新行列数不够，列被截断到新行行尾。

求从 $(s_l,s_c)$ 到 $(e_l,e_c)$ 的最少按键数。

## 题目思路

思路与[这篇题解](https://www.luogu.com.cn/article/rf6b8ds7)完全相同，这里只写相对它的改动。

**1. 区间最小值：ST 表 → 从 $e_l$ 向两边递推**

原题解的瓶颈在统计答案时的 RMQ，用 ST 表做到 $O(n\log n)$。

但答案式子里只有 `qry(sl, el)` 和 `qry(i, el)` 两类查询，**右端点恒为 $e_l$**。一端固定的 RMQ 不需要 ST 表，令 $minn_i$ 表示 $l$ 在 $i$ 与 $e_l$ 之间（含端点）的最小值，从 $e_l$ 向左右各递推一遍即可：

$$minn_{e_l}=a_{e_l},\qquad minn_i=\min(a_i,minn_{i+1})\ (i<e_l),\qquad minn_i=\min(a_i,minn_{i-1})\ (i>e_l).$$

时间 $O(n\log n)\to O(n)$，空间也从 $O(n\log n)$ 降到 $O(n)$。

**2. 两轮扫描 → 一轮**

原题解把向下扫和向上扫做了两轮来模拟两次特殊移动，但实际上，只需要进行一轮即可，理由如下：

定义最左侧向左移动的特殊移动方式为左绕，最右侧向右移动的特殊移动方式为右绕。

则首先最多存在一次左绕和一次右绕，我们考虑移动顺序，很容易证明有特殊移动必定只有三种情况：

1. 先一次右绕，再一次左绕。

2. 只有右绕。

3. 只有左绕。

向下扫处理的是情况 2 和情况 1 的第一部分（右绕），向上扫处理的是情况 3 和情况 1 的第二部分（左绕），故只需进行一轮，先下扫再上扫。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
const ll N=1e6+10;
ll n,sl,sc,el,ec,l[N],minn[N],L[N],R[N];
void solve(){
	cin >> n >> sl >> sc >> el >> ec;
	for(int i=1;i<=n;i++){
		cin >> l[i]; l[i]++;
	}
	minn[el]=l[el];
	for(int i=el-1;i>=1;i--) minn[i]=min(minn[i+1],l[i]);
	for(int i=el+1;i<=n;i++) minn[i]=min(minn[i-1],l[i]);
	ll id=sc;
	for(int i=sl;i>=1;i--){
		id=min(id,l[i]);
		L[i]=abs(sl-i)+id-1;
		R[i]=abs(sl-i)+l[i]-id;
	}
	id=sc;
	for(int i=sl;i<=n;i++){
		id=min(id,l[i]);
		L[i]=abs(sl-i)+id-1;
		R[i]=abs(sl-i)+l[i]-id;
	}
	for(int i=2;i<=n;i++) L[i]=min(L[i],min(L[i-1]+1,R[i-1]+1));
	for(int i=n-1;i>=1;i--){
		L[i]=min(L[i],L[i+1]+1);
		R[i]=min(R[i],L[i+1]+1);
	}
	ll ans=abs(sl-el)+abs(ec-min(sc,minn[sl]));
	for(int i=1;i<=n;i++){
		ans=min(ans,L[i]+abs(i-el)+ec-1);
		ans=min(ans,R[i]+abs(i-el)+abs(ec-minn[i]));
	}
	cout << ans << "\n";
	return ;
}
ll T=1;
int main(){
//	freopen(".in","r",stdin);
//	freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
//    cin >> T;
    while(T--) solve();
    return 0;
}
```
## 时空复杂度

优化后，时间复杂度 $O(n)$，空间复杂度 $O(n)$。


:::info[AI使用说明]
本文使用 DeepSeek 进行了润色。
:::
